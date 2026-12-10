# ADCIRC Job Submission Example

This example demonstrates how to submit, monitor, and post-process an ADCIRC simulation using dapi. ADCIRC (ADvanced CIRCulation) is a finite-element coastal ocean model widely used in storm surge, tidal circulation, and coastal flooding research.

[![Try on DesignSafe](https://raw.githubusercontent.com/DesignSafe-CI/dapi/main/DesignSafe-Badge.svg)](https://jupyter.designsafe-ci.org/hub/user-redirect/lab/tree/CommunityData/dapi/adcirc/adcirc-dapi.ipynb)

For general job submission concepts, see [Jobs](../jobs.md).

## Complete Example

### Step 1: Install and Import dapi

```python
# Install dapi package
%pip install dapi --quiet

# Import required modules
from dapi import DSClient
import os
import json
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.tri as mtri
from mpl_toolkits.axes_grid1 import make_axes_locatable
from datetime import date
```

### Step 2: Initialize Client

```python
ds = DSClient()
```

### Step 3: Configure Job Parameters

The example uses the Shinnecock Inlet test case from DesignSafe CommunityData — a tidal inlet on Long Island, NY commonly used to validate ADCIRC.

```python
ds_path = "/CommunityData/Use Case Products/ADCIRC/adcirc/adcirc_shinnecock_inlet"
# ds_path = os.getcwd() + "/adcirc_shinnecock_inlet"  # if copied to MyData

tacc_allocation = "your_allocation"
input_uri = ds.files.to_uri(ds_path)
print(f"Input Directory Tapis URI: {input_uri}")
```

### Step 4: Generate Job Dictionary

```python
job_dict = ds.jobs.generate(
    app_id="adcirc",
    input_dir_uri=input_uri,
    allocation=tacc_allocation,
    queue="skx-dev",
    max_minutes=30,
    job_name="dapi-adcirc",
    archive_system="designsafe",
    archive_path="adcirc-results",
)
print(json.dumps(job_dict, indent=2, default=str))
```

### Step 5: Customize Job Request

```python
job_dict['name'] = "dapi-adcirc-modified"
job_dict['coresPerNode'] = 40
```

### Step 6: Submit Job

```python
submitted_job = ds.jobs.submit(job_dict)
print(f"Job launched with UUID: {submitted_job.uuid}")
print("Can also check in DesignSafe portal under - Workspace > Tools & Application > Job Status")
```

### Step 7: Monitor Job

```python
final_status = submitted_job.monitor(interval=15)
print(f"Job finished with status: {final_status}")
```

### Step 8: Check Results

```python
ds.jobs.interpret_status(final_status, submitted_job.uuid)
submitted_job.print_runtime_summary(verbose=False)
```

### Step 9: Access Job Archive and Results

ADCIRC outputs are archived in the `adcirc-inputs/` subdirectory. The `control/` subdirectory contains reference outputs used for regression testing.

```python
archive_uri = submitted_job.archive_uri
local_archive_path = ds.files.to_path(archive_uri)
print(f"Archive URI: {archive_uri}")
print(f"Local archive path: {local_archive_path}")
```

## Post-processing Results

### Helper Functions

```python
def read_fort14(filepath):
    """Read ADCIRC mesh file (fort.14).
    Returns x, y (lon/lat), z (depth, +down), elements (0-indexed),
    open_bd_idx and land_bd_idx (0-indexed node arrays).
    """
    with open(filepath) as f:
        f.readline()                               # title
        n_elm, n_node = map(int, f.readline().split())
        x = np.zeros(n_node); y = np.zeros(n_node); z = np.zeros(n_node)
        for i in range(n_node):
            _, xi, yi, zi = f.readline().split()
            x[i], y[i], z[i] = float(xi), float(yi), float(zi)
        elements = np.empty((n_elm, 3), dtype=int)
        for e in range(n_elm):
            _, _, n1, n2, n3 = f.readline().split()
            elements[e] = int(n1)-1, int(n2)-1, int(n3)-1
        f.readline()                               # number of open boundary segments
        f.readline()                               # total open boundary nodes
        n_open = int(f.readline().split()[0])
        open_bd_idx = np.array([int(f.readline())-1 for _ in range(n_open)])
        f.readline()                               # number of land boundary segments
        f.readline()                               # total land boundary nodes
        n_land = int(f.readline().split()[0])
        land_bd_idx = np.array([int(f.readline())-1 for _ in range(n_land)])
    return x, y, z, elements, open_bd_idx, land_bd_idx


def read_fort63(filepath):
    """Read water surface elevation time series (fort.63).
    Returns times (s) and wse shape (n_times, n_nodes).
    """
    with open(filepath) as f:
        f.readline()
        parts = f.readline().split()
        n_records, n_nodes = int(parts[0]), int(parts[1])
        times, records = [], []
        for _ in range(n_records):
            times.append(float(f.readline().split()[0]))
            vals = np.empty(n_nodes)
            for i in range(n_nodes):
                v = float(f.readline().split()[1])
                vals[i] = np.nan if v <= -99998 else v
            records.append(vals)
    return np.array(times), np.array(records)


def read_fort64(filepath):
    """Read depth-averaged velocity time series (fort.64).
    Returns times (s), u and v each shape (n_times, n_nodes).
    """
    with open(filepath) as f:
        f.readline()
        parts = f.readline().split()
        n_records, n_nodes = int(parts[0]), int(parts[1])
        times, u_rec, v_rec = [], [], []
        for _ in range(n_records):
            times.append(float(f.readline().split()[0]))
            u_vals = np.empty(n_nodes); v_vals = np.empty(n_nodes)
            for i in range(n_nodes):
                p = f.readline().split()
                ui, vi = float(p[1]), float(p[2])
                u_vals[i] = np.nan if ui <= -99998 else ui
                v_vals[i] = np.nan if vi <= -99998 else vi
            u_rec.append(u_vals); v_rec.append(v_vals)
    return np.array(times), np.array(u_rec), np.array(v_rec)
```

### Set Up File Paths

```python
from pathlib import Path

results_dir = Path(local_archive_path) / 'adcirc-inputs'
mesh_file   = results_dir / 'fort.14'
fort63_file = results_dir / 'fort.63'
fort64_file = results_dir / 'fort.64'
```

### Read Mesh (fort.14)

```python
x, y, z, elements, open_bd_idx, land_bd_idx = read_fort14(mesh_file)
print(f'Mesh: {len(x):,} nodes, {len(elements):,} elements')
print(f'Longitude: {x.min():.4f}° to {x.max():.4f}°')
print(f'Latitude:  {y.min():.4f}° to {y.max():.4f}°')
```

Plot the mesh skeleton with open and land boundaries highlighted. The open boundary (red) is the offshore semicircle where tidal forcing is applied; the land boundary (green) follows the coastline.

```python
fig, ax = plt.subplots(figsize=(10, 7))
plt.triplot(x, y, elements, lw=0.3, color='gray')
ax.plot(x[open_bd_idx], y[open_bd_idx], 'r.', ms=2, label='Open boundary')
ax.plot(x[land_bd_idx], y[land_bd_idx], 'g.', ms=2, label='Land boundary')
ax.legend()
ax.set_xlabel('Longitude')
ax.set_ylabel('Latitude')
ax.set_aspect('equal')
```

### Water Surface Elevation (fort.63)

```python
times, wse = read_fort63(fort63_file)
print(f'Time steps: {len(times)}, Nodes: {wse.shape[1]:,}')
print(f'Simulation duration: {times[-1]/3600:.1f} hours')
```

Plot the water surface elevation at the first time step:

```python
vmin_wse = np.nanmin(wse)
vmax_wse = np.nanmax(wse)
levels_wse = np.linspace(vmin_wse, vmax_wse, 21)

tri = mtri.Triangulation(x, y, elements)
tri.set_mask(np.any(np.isnan(wse[0][elements]), axis=1))

fig, ax = plt.subplots(figsize=(10, 7))
tcf = ax.tricontourf(tri, np.nan_to_num(wse[0]), levels=levels_wse, cmap='RdBu')
divider = make_axes_locatable(ax)
cax = divider.append_axes('right', size='5%', pad=0.1)
plt.colorbar(tcf, cax=cax, label='Water Surface Elevation (m)')
ax.set_xlabel('Longitude')
ax.set_ylabel('Latitude')
ax.set_title(f't = {times[0]/3600:.1f} h')
ax.set_aspect('equal')
plt.tight_layout()
plt.show()
```

Animate the tidal wave propagation over time:

```python
from matplotlib.animation import FuncAnimation
import matplotlib.colors as mcolors
import matplotlib.cm as mcm
from IPython.display import HTML

fig, ax = plt.subplots()
vmin, vmax = -1.0, 1.0
levels = np.linspace(vmin, vmax, 101)
cmap = 'RdBu'

tri = mtri.Triangulation(x, y, elements)
ax.set_xlabel('Longitude')
ax.set_ylabel('Latitude')
ax.set_aspect('equal')

divider = make_axes_locatable(ax)
cax = divider.append_axes('right', size='5%', pad=0.1)
sm = mcm.ScalarMappable(cmap=cmap, norm=mcolors.Normalize(vmin=vmin, vmax=vmax))
sm.set_array([])
fig.colorbar(sm, cax=cax, label='Water Surface Elevation (m)')

def make_frame(frame):
    for coll in ax.collections:
        coll.remove()
    tri.set_mask(np.any(np.isnan(wse[frame][elements]), axis=1))
    ax.tricontourf(tri, np.nan_to_num(wse[frame]), levels=levels, cmap=cmap)
    ax.set_title(f't = {times[frame]/3600:.1f} h')

anim = FuncAnimation(fig, make_frame, frames=len(times), interval=200)
HTML(anim.to_jshtml())
```

### Velocity Field (fort.64)

`fort.64` stores depth-averaged velocity components (u, v) at every node. Speed magnitude is `sqrt(u² + v²)`.

```python
times, u, v = read_fort64(fort64_file)
speed = np.sqrt(u**2 + v**2)
```

Animate speed with velocity vectors:

```python
fig, ax = plt.subplots()
vmin, vmax = 0, np.nanmax(speed)
levels = np.linspace(vmin, vmax, 21)
cmap = 'YlOrRd'

tri = mtri.Triangulation(x, y, elements)
ax.set_xlabel('Longitude')
ax.set_ylabel('Latitude')
ax.set_aspect('equal')

divider = make_axes_locatable(ax)
cax = divider.append_axes('right', size='5%', pad=0.1)
sm = mcm.ScalarMappable(cmap=cmap, norm=mcolors.Normalize(vmin=vmin, vmax=vmax))
sm.set_array([])
fig.colorbar(sm, cax=cax, label='Speed (m/s)')

stride = 5
qx, qy = x[::stride], y[::stride]

def make_frame(frame):
    for coll in ax.collections:
        coll.remove()
    tri.set_mask(np.any(np.isnan(speed[frame][elements]), axis=1))
    ax.tricontourf(tri, np.nan_to_num(speed[frame]), levels=levels, cmap=cmap)
    ax.quiver(qx, qy, u[frame][::stride], v[frame][::stride],
              scale=5, width=0.002, color='k', alpha=0.6)
    ax.set_title(f't = {times[frame]/3600:.1f} h')

anim = FuncAnimation(fig, make_frame, frames=len(times), interval=200)
HTML(anim.to_jshtml())
```
