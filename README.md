# PIB Robot - MuJoCo Simulator

A MuJoCo WebAssembly-based physics simulator for the PIB (Personal Indoor Bot) robot.

## Features

- **WebAssembly-based Physics**: Runs MuJoCo physics simulation entirely in the browser
- **PIB Robot Model**: Full URDF-to-MuJoCo converted robot with 35 actuated joints
- **Interactive Controls**: Real-time actuator control via GUI interface
- **Modern UI**: Dark-themed interface with green accents matching ROBA brand
- **Purple Gradient Environment**: Stylized lighting and visual effects

## Quick Start

### Prerequisites

- Node.js (v16 or higher)
- Python 3 (for local HTTP server)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/pib_mujoco.git
cd pib_mujoco
```

2. Install dependencies:
```bash
npm install
```

3. Start the local server:
```bash
python3 -m http.server 8100
```

4. Open your browser and navigate to:
```
http://localhost:8100
```

## Project Structure

```
pib_mujoco/
├── assets/
│   ├── scenes/
│   │   ├── pib_from_urdf.xml    # Main robot scene
│   │   └── *.stl                # Robot mesh files (15 STL files)
│   └── favicon.png              # ROBA favicon
├── src/
│   ├── main.js                  # Main Three.js + MuJoCo setup
│   └── mujocoUtils.js           # MuJoCo utility functions
├── index.html                   # Entry point with custom GUI styling
└── package.json                 # Node dependencies
```

## Robot Specifications

- **Total Joints**: 35 actuated joints
- **Body Parts**: Head (2 joints), arms (shoulder, elbow, wrist), hands (finger joints)
- **Mesh Files**: 15 STL files for accurate robot geometry
- **Actuators**: Motor-based control with appropriate gear ratios
- **Inertial Properties**: Preserved from original URDF

## Controls

The GUI panel on the right provides:
- **Example Scene**: Scene selector (PIB Robot)
- **Simulation**: Pause/Resume simulation
- **Actuators**: Individual joint control sliders for all 35 joints
- **Noise Settings**: Add control noise for testing

## Customization

### Changing Visual Style

Edit the gradient colors in `assets/scenes/pib_from_urdf.xml`:

```xml
<texture name="gradient" type="2d" builtin="gradient"
         rgb1="0.5 0.2 0.8" rgb2="0.8 0.3 1"/>
```

### Modifying GUI Colors

Update CSS variables in `index.html`:

```css
.lil-gui {
    --background-color: #0D0D0D;
    --title-text-color: #22C55E;
    /* ... */
}
```

## Technical Details

- **MuJoCo Version**: 2.3.1 (WebAssembly)
- **Three.js**: Latest module version
- **Rendering**: WebGL with shadow mapping
- **Physics Timestep**: 0.002s
- **File Format**: STL meshes with MuJoCo XML scene

## Development

### Adding New Scenes

1. Place your `.xml` scene file in `assets/scenes/`
2. Add mesh files (`.stl`, `.obj`) to the same directory
3. Update `mujocoUtils.js` to include your files in the download list

### Modifying Actuators

Edit the `<actuator>` section in `pib_from_urdf.xml`:

```xml
<motor name="joint_name" gear="40" joint="joint_name" ctrlrange="-1 1"/>
```

## Browser Compatibility

- Chrome/Edge (recommended)
- Firefox
- Safari (WebAssembly support required)

## Credits

- **MuJoCo**: Physics simulation by DeepMind
- **Three.js**: 3D rendering library
- **ROBA Platform**: Robot development platform

## License

MIT License - Feel free to use and modify for your robotics projects.

## Support

For issues and questions, please open an issue on GitHub.
