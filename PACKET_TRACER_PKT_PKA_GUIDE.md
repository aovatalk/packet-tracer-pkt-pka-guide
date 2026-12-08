# Guide: Creating, Inspecting, and Editing Cisco Packet Tracer `.pkt` and `.pka` Files

This guide explains how any agent can inspect, modify, create, and verify Cisco Packet Tracer `.pkt` (lab topology) and `.pka` (graded activity/exam) files from the command line without needing the Packet Tracer GUI.

---

## 1. Container Format & Tooling

Both `.pkt` and `.pka` files (Packet Tracer 7.x–9.x) share the **exact same binary container format**:

```text
Plaintext UTF-8 XML
  -> Qt qCompress (4-byte big-endian uncompressed size + zlib stream)
  -> Stage-2 positional XOR obfuscation
  -> Twofish-128 EAX authenticated encryption (+ 16-byte tag)
  -> Stage-1 reverse + XOR obfuscation
  -> .pkt / .pka file
```

> **Note:** Legacy Packet Tracer 4.x/5.x files (such as some old bundled examples) may use an older format that fails EAX authentication. Modern `.pkt` and `.pka` files created by Packet Tracer 6+/8+/9+ use the Twofish/EAX pipeline above.

### Pure-Python Tooling (`Unpacket`)
Use `Punkcake21/Unpacket` (zero external Python dependencies):

```bash
git clone --depth 1 https://github.com/Punkcake21/Unpacket.git /tmp/Unpacket
```

- **Decrypt `.pkt` or `.pka` → `.xml`:**
  ```bash
  python3 /tmp/Unpacket/unpacket.py input.pkt -o output.xml
  python3 /tmp/Unpacket/unpacket.py input.pka -o output.xml
  ```
- **Encrypt `.xml` → `.pkt` or `.pka`:**
  ```bash
  python3 /tmp/Unpacket/repacket.py modified.xml -o output.pkt
  python3 /tmp/Unpacket/repacket.py modified.xml -o output.pka
  ```
- **Direct Python decryption (when older XML contains invalid control characters):**
  ```python
  import re, sys, xml.etree.ElementTree as ET
  sys.path.insert(0, "/tmp/Unpacket")
  from Decipher.pt_crypto import decrypt_pkt

  raw = decrypt_pkt(open("input.pka", "rb").read()).decode("utf-8", errors="replace")
  clean = re.sub(r"[\x00-\x08\x0b\x0c\x0e-\x1f]", "", raw)
  root = ET.fromstring(clean)
  ```

### Reference Templates on This Host
- **Local Packet Tracer 9.0.1 install:** `/usr/local/bin/packettracer` → `/opt/pt/packettracer.AppImage`
- **Bundled `.pkt` / `.pka` examples inside AppImage:** mount with `/opt/pt/packettracer.AppImage --appimage-mount` and inspect `/tmp/.mount_*/opt/pt/saves/`.
- **Workspace examples in `/root/test/`:**
  - `practical_1_full_ip_routing.pkt` / `.xml` (base 2-router, 2-switch, 4-host topology)
  - `acl_practical_lab.pkt` (clean ungraded ACL practice lab)
  - `acl_practical_demo.pkt` (solved ACL lab)
  - `acl_practical_exam.pka` (100-point auto-graded ACL exam activity)

---

## 2. Core Strategy: Always Start from a Valid Template

**Do not hand-write Packet Tracer XML from scratch.** Packet Tracer devices require exact hardware module hierarchies, port types, MAC/BIA addresses, `SAVE_REF_ID` values, `LINKS` cable bindings, and workspace coordinates.

Instead:
1. Start from an existing unpacked `.pkt` or `.pka` template whose device/link topology matches what you need (or unpack one from `/opt/pt/saves/`).
2. Modify device names, IP settings, IOS configs, instructions, and grading nodes in XML.
3. Repack with `repacket.py` and **always run a round-trip verification** (`repacket.py` → `unpacket.py`) to confirm valid compression, encryption, and well-formed XML.

---

## 3. Anatomy of a `.pkt` File (`<PACKETTRACER5>`)

Top-level sections of a `.pkt` XML file:
- `<VERSION>`: Packet Tracer version string (e.g. `8.2.1.0118` or `9.0.0.0000`).
- `<NETWORK>`:
  - `<DESCRIPTION>`: Topology description text.
  - `<DEVICES>` → `<DEVICE>` entries (each has `<ENGINE>` and `<WORKSPACE>`).
  - `<LINKS>` → `<LINK>` → `<CABLE>` connecting `<FROM>`/`<TO>` (`save-ref-id:...`) and `<PORT>` names (`FastEthernet0`, `FastEthernet0/0`, etc.).
- `<PHYSICALWORKSPACE>`: Physical rack/closet/device placement tree.
- `<SCENARIOSET>`: Saved test PDUs (`<SCENARIO>` → `<PDU>`).
- `<COMMAND_LOGS>`: Historical CLI command logs.

### Important Consistency Rules When Editing `.pkt` Devices

1. **Renaming a device (`<NAME>`):**
   Every device's `<NAME>` appears in **two places**:
   - `<NETWORK><DEVICES><DEVICE><ENGINE><NAME>`
   - `<PHYSICALWORKSPACE>...<NAME>`
   Update **all** matching `<NAME>` elements in `root.iter('NAME')` so the logical and physical workspaces stay in sync.

2. **Configuring a PC / Laptop (`PC-PT`, `Laptop-PT`):**
   Update **both** the interface `<PORT>` and the engine `<GATEWAY>`:
   - Find the `eCopperFastEthernet` `<PORT>` under `<ENGINE>`:
     - `<IP>`: host IPv4 address (e.g. `192.168.10.10`)
     - `<SUBNET>`: subnet mask (e.g. `255.255.255.0`)
     - `<PORT_GATEWAY>`: default gateway (e.g. `192.168.10.1`)
   - Also set `<ENGINE><GATEWAY>` to the same default gateway IP (`192.168.10.1`).

3. **Configuring a Router / Switch (e.g. `1841`, `2960-24TT`):**
   - Update `<PORT><IP>` and `<PORT><SUBNET>` on each `eCopperFastEthernet` port (index `0` = `FastEthernet0/0`, index `1` = `FastEthernet0/1`, etc.), and keep `<POWER>true</POWER>` and `<UP_METHOD>3</UP_METHOD>` for active interfaces.
   - Update **both** `<RUNNINGCONFIG>` and `<STARTUPCONFIG>` under `<ENGINE>` using `<LINE>` child elements containing standard Cisco IOS lines (starting with `!`, `version 12.4` / `15.0`, `hostname ...`, `interface ...`, `ip route ...`, `access-list ...`, ending with `end`).
   - Example ACL lines on a router:
     - Under `interface FastEthernet0/0`: ` ip access-group 100 in` (or ` ip access-group 10 out`)
     - Global config: `access-list 100 deny icmp host 192.168.10.11 host 192.168.20.10` and `access-list 100 permit ip any any`

4. **Cleaning template artifacts:**
   - Clear `<COMMAND_LOGS>` (`cmd_logs.clear()`) and remove stale `<PDU>` elements from `<SCENARIOSET><SCENARIO>` so old lab test packets don't clutter the new lab.

---

## 4. Anatomy of a `.pka` Exam File (`<PACKETTRACER5_ACTIVITY>`)

A `.pka` file wraps **three** `<PACKETTRACER5>` networks plus assessment, locking, and instruction sections:

- `<VERSION>`: e.g. `9.0.0.0000`.
- **Three `<PACKETTRACER5>` elements (in order):**
  1. `PACKETTRACER5[0]`: **Current working network** (what the student sees on open; usually starts equal to `PACKETTRACER5[1]`).
  2. `PACKETTRACER5[1]`: **Initial network** (used when clicking *Reset Activity*).
  3. `PACKETTRACER5[2]`: **Answer network** (the solved reference topology).
- `<COMPARISONS>`: Grading rubric tree (`<NODE>` hierarchy).
- `<INITIALSETUP>`: Baseline node tree matching `PACKETTRACER5[1]` (`checkType="0"`).
- `<LOCKINGTREE enabled="no|yes">`: Restricts UI features (`Switching to Logical`, `Switching to Physical`, `Switching to Simulation`, `Copy and Paste`, `Save Activity`, etc.).
- `<OPTIONS>`: Additional UI hide/lock flags (`HIDECONFIGOFROUTERANDSWITCH`, `HIDECLIOFROUTERANDSWITCH`, `PASS`, etc.).
- `<ACTIVITY ENABLED="yes" TIMERTYPE="0" ELAPSED="0" COUNTDOWNMS="0" COUNTDOWNLEFT="0" PASS="">`:
  - `TIMERTYPE="0"` = elapsed stopwatch; `TIMERTYPE="1"` = countdown timer in ms.
  - `<INSTRUCTIONS><PAGE>`: HTML instructions displayed in the Activity Wizard/Window.
- `<VARIABLE_MANAGER>`: Randomized pools (`SEED_POOLS`, `NUMBER_POOLS`, `STRING_POOLS`, `IP_POOLS`, `VARIABLES_POOLS`).
- `<COMPONENT_LIST>`: e.g. `Other, Physical, Ip, Routing, Acl, Nat, Switching`.
- `<OVERALL_INCOMPLETE_FEEDBACK>` and `<OVERALL_COMPLETE_FEEDBACK>`: HTML pass/incomplete messages.

### `<COMPARISONS>` Grading Node Schema

Each `<NODE>` has:
```xml
<NODE>
  <NAME variableName="" eclass="2" variableEnabled="true" checkType="2"
        nodeValue="100" incorrectFeedback="" headNode="false">Access-group In</NAME>
  <ID>Access-group In</ID>
  <COMPONENTS>Acl</COMPONENTS>
  <POINTS>25</POINTS>
</NODE>
```

Key attributes on `<NAME>`:
- `checkType="0"`: Not graded.
- `checkType="1"`: Container/parent node enabled for traversal (`Network`, `R1`, `Ports`, `FastEthernet0/0`).
- `checkType="2"`: Graded leaf/value comparison against `nodeValue`.
- `POINTS`: Integer score awarded when matched.
- `COMPONENTS`: Must match a category in `<COMPONENT_LIST>` (e.g. `Acl`, `Ip`, `Routing`, `Physical`, `Switching`).

#### Router ACL Grading Nodes (Observed in Packet Tracer `.pka` Files)
Under `Network` → `<RouterName>`:
1. **Interface ACL binding:**
   `Ports` → `FastEthernet0/0` → `<ID>Access-group In</ID>` or `<ID>Access-group Out</ID>`
   - `checkType="2"`, `nodeValue="<acl_number_or_name>"`, `eclass="2"`, `variableEnabled="true"`
2. **ACL ruleset:**
   `<ID>ACL</ID>` (`checkType="2"`, `headNode="true"`, `POINTS="0"`) → child `<NODE>`:
   - `<ID><acl_number_or_name></ID>`, `<NAME ... checkType="2" nodeValue="rule1&#10;rule2"><acl_number_or_name></NAME>`
   - Multi-line ACL entries in `nodeValue` are newline-separated (`\n`), matching the order in `show access-lists` / running-config without the `access-list <id>` prefix (e.g. `deny 192.168.10.10\npermit any`).

---

## 5. Step-by-Step Workflow to Build a New `.pkt` or `.pka`

1. **Unpack a valid base template** into `/tmp/base.xml`:
   ```bash
   python3 /tmp/Unpacket/unpacket.py /path/to/template.pkt -o /tmp/base.xml
   ```
2. **Edit the XML with a Python script (`xml.etree.ElementTree`):**
   - Update `<NAME>`, `<PORT>` IPs/masks/gateways, `<GATEWAY>`, `<RUNNINGCONFIG>`, and `<STARTUPCONFIG>`.
   - Clear `<COMMAND_LOGS>` and stale `<PDU>` entries.
   - For `.pka`: embed `[working_pt, initial_pt, answer_pt]` inside `<PACKETTRACER5_ACTIVITY>`, populate `<COMPARISONS>`, `<INITIALSETUP>`, `<ACTIVITY><INSTRUCTIONS><PAGE>`, and feedback tags.
3. **Pack to `.pkt` or `.pka`:**
   ```bash
   python3 /tmp/Unpacket/repacket.py /tmp/edited.xml -o /root/test/my_lab.pkt
   # or
   python3 /tmp/Unpacket/repacket.py /tmp/edited_activity.xml -o /root/test/my_exam.pka
   ```
4. **Verify round-trip integrity (mandatory):**
   ```bash
   python3 /tmp/Unpacket/unpacket.py /root/test/my_exam.pka -o /tmp/verify.xml
   ```
   Confirm `unpacket.py` reports `[+] Success! Decryption complete.` and inspect the parsed `<RUNNINGCONFIG>`, `<PORT>` IPs, `<GATEWAY>`, and `<COMPARISONS>` point totals.
5. **Runtime testing note:** `repacket.py` + `unpacket.py` verifies container encryption, compression, and XML schema validity. Live packet forwarding and Activity grading still require opening the file in Cisco Packet Tracer (which needs `libopengl0`, `libpulse0`, and an X11/VNC display on headless Linux servers).
