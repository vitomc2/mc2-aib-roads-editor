# AIB Road Network

Blender addon for viewing and editing AI road network files (`.aib`) for **Midnight Club 2**.  
Import the network, move nodes and refine edges directly in the viewport, then export the changes back to the game.

**Author:** TEK Vito · **Version:** 1.5 · **Blender:** 5.1.0+ · **Languages:** English / Русский

---

## Requirements

- **Blender 5.1.0** or newer
- **[mc2-map-toolkit](https://github.com/jtxredline/mc2-map-toolkit/releases)** — load the city mesh into Blender first (required for visual reference and correct node placement)
- The `.aib` network files from your MC2 installation (located in the game's `city/` folder)

---

## Installation

1. Build the city in Blender using **mc2-map-toolkit**
2. Download `aib_road_network.zip` from [Releases](../../releases)
3. **Edit → Preferences → Add-ons → Install from Disk…** → select the zip
4. Enable **AIB Road Network**
5. Open **3D Viewport → N panel → "AIB"** tab

---

## What is a .aib file?

A `.aib` (AI Binary) file defines all AI navigation paths for one city:

| Network type | What it controls |
|---|---|
| **Roads** | Standard traffic and opponent AI routes |
| **Intersections** | Junction logic between road segments |
| **Freeway** | Highway lanes |
| **Off-ramps** | Freeway exit paths |
| **Pedestrian** | Foot traffic paths |
| **Railway** | Train tracks |
| **Underground** | Tunnel sections |

Internally the file stores **nodes** (positions with direction vectors) and **rails** (directed connections between nodes with speed and road ID).

---

## Workflow

```
Load city mesh (mc2-map-toolkit) → Import .aib → Edit nodes / refine edges → Export
```

---

## Panel Overview

The **AIB** tab in the N-panel contains everything:

### Import
- Click **Open .aib file…** → file browser opens filtered to `.aib`
- After import, all network types appear as separate collections under `AIB_{name}`
- Each node is a mesh vertex; each rail is a mesh edge
- The viewport automatically frames the imported network

**Network stats** are shown after import:
- Roads, Intersections, Freeway, Off-ramps, Pedestrian, Railway, Underground — count per type

**Selected road info** — when you select a mesh object the panel shows:
- Road ID
- Road name
- Road type

### Edit Tools

#### Move nodes
Select any mesh object from the network and move its vertices with standard Blender tools (**G**, **G+X/Y/Z**, etc.) in Edit Mode or by moving the object in Object Mode.  
All position changes are written to the `.aib` on export.

#### Refine Edge (add intermediate points)
Use this to add new waypoints on an existing road segment — useful for adjusting a curve or adding a bend.

1. Click **Refine edge…**
2. Hover over any edge in the network — it highlights in yellow
3. **LMB** to select the edge
4. Move mouse to position a new point, **Scroll ↑↓** to adjust height (Z)
5. **LMB** to place the point (repeat for multiple points)
6. **Ctrl+Z** to undo last placed point
7. **Enter** to apply — new vertices are inserted into the mesh, old edge is removed
8. **RMB** or **ESC** to cancel at any time

The header bar always shows the current state:
```
N pts  |  Z=5.0  |  Move=XY  Scroll=height  LMB=place  Ctrl+Z=undo  Enter=apply  RMB=cancel
```

New nodes get `node_id = -1` (unassigned) and are written as appended nodes on export.

### Export

Click **Export AIB Network** — a confirmation dialog appears showing:

| Option | Result |
|---|---|
| **Default (unchecked)** | Writes `{name}_patched.aib` next to the original — original is untouched |
| **Replace original (checked)** | Backs up original as `{name}_YYYYMMDD_HHMMSS_orig.aib`, then overwrites the original file |

The output filename is shown in the panel before you click export.

**What gets exported:**
- All moved node positions (patched in-place at original node offsets)
- New nodes appended to the node section (from Refine Edge or new road objects)
- New rails appended to the rail section
- Original rails that were refined: their destination is redirected to the first new intermediate node; the rest of the chain is appended

### Backup / Restore

After export the **Backup** section appears. Click **Restore backup…** to open a file picker showing all `.aib` files in the same folder as the loaded network.

- Original backups (`_orig`) are listed first
- Select a file → optionally keep the current version as `{city}_ver_{datetime}.aib` → confirm
- The scene is cleared and the selected file is reimported automatically

---

## Coordinate System

```
File  →  Blender:   bx = −fx,   by = fz,   bz = fy
Blender  →  File:   fx = −bx,   fy = bz,   fz = by
```

All conversions are handled automatically on import and export.

---

## Binary Format Details

The `.aib` file starts with magic bytes `TSV1` and contains tagged sections:

| Tag | Section | Record size |
|---|---|---|
| `0x4100` | GeneralInfo — node count, rail count | — |
| `0x4101` | Node data | 28 bytes/node |
| `0x4103` | Road data type 1 | — |
| `0x4107` | Road data type 2 | — |
| `0x4108` | Metadata | — |
| `0x4109` | Rail data | 20 bytes/rail |

**Node record (28 bytes):**
```
float x, y_height, z    — position (file space)
float dx, dy, dz        — direction vector
int16 railId            — index of first outgoing rail
uint8 nRailOut          — number of outgoing rails
uint8 flags
```

**Rail record (20 bytes):**
```
int16 nodeA, nodeB      — connected nodes
int16 speed             — AI speed on this segment
int16 w06               — unknown
int16 length            — segment length in cm
int16 w0a, w0c, w0e     — unknown
int16 roadId            — road identifier
int16 flags             — e.g. 256 = normal road
```

---

## Tips

**Selecting nodes:**
- Switch to Edit Mode on any network mesh to select individual vertices
- Use **Alt+LMB** to select an entire edge loop

**Height adjustment:**
- During Refine Edge, Scroll changes Z in steps of 0.5 units
- For precise positions, place a point then move it with **G+Z** in Edit Mode

**After export:**
- The `_patched.aib` is ready to copy into your MC2 city folder
- Original file is always preserved unless you explicitly checked "Replace original"

**Multiple networks:**
- You can import multiple `.aib` files — each appears as a separate `AIB_*` collection
- Export targets the most recently imported network (the first collection with `aib_source_path`)

---

## Troubleshooting

**"Not a valid .aib file"**  
→ The selected file doesn't start with `TSV1`. Make sure you're selecting a proper MC2 `.aib` file, not a different format.

**Nodes appear in wrong position after import**  
→ Make sure the city was built with mc2-map-toolkit at the correct scale before importing the network.

**Export writes 0 patched nodes**  
→ The exported mesh objects must belong to the `AIB_*` collection with a valid `aib_source_path` custom property. Don't move objects out of the collection.

**Refine Edge: Enter does nothing**  
→ You need to place at least one point (LMB) before pressing Enter. If no points are placed, the edge is unchanged.

**After Restore Backup, the scene doesn't reload**  
→ The reimport runs automatically. If it fails, a Python error appears in the System Console (**Window → Toggle System Console**). The restored file is still on disk — you can import it manually.

---

*For the Midnight Club 2 modding community.*
