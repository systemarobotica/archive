# The Robot Archive

A community-maintained, open-access database of all known robots, organized by the [Robot Taxonomy](https://systemarobotica.com/archive) from *Systema Robotica* by Ali Ahmed.

## Taxonomy Structure

The archive uses a hierarchical classification system:

```
Robotica (realm)
├── Androids — human-mimicking robots
│   ├── Mechanoids (metallic humanoids)
│   ├── Synthoids (lifelike synthetic skin)
│   ├── Plastoids (pliable materials)
│   └── Colossals (>5m humanoids)
├── Bionics — biological creature-mimicking robots
│   ├── Zooids (animal/insect-like, >1mm)
│   ├── Microbots (<1mm)
│   └── Nanobots (<1μm)
├── Vessels — transportation/exploration robots
│   ├── Autons (land)
│   ├── Drones (air)
│   ├── Mariners (water)
│   └── Rovers (space)
├── Automata — fixed-environment robots
│   ├── Articulators (robotic arms)
│   ├── Mechatrons (large industrial, >200kg)
│   ├── Terminals (stationary)
│   ├── Servons (service, <200kg)
│   └── Automatons (companions/toys, <1m)
├── Megatech — megastructure robots (>1M m³)
│   ├── Planetoids
│   ├── Starships
│   └── Arcologies
└── Spectra — boundary-transcending robots
    ├── Virtuoids (virtual/holographic)
    ├── Morphbots (shape-shifting)
    └── Ethereals (energy-based)
```

## Data Format

All robot data lives in [`taxonomy.json`](./taxonomy.json). Each entry follows this structure:

```json
{
  "name": "Mechanoids",
  "level": "scheme",
  "definition": "Mechanical humanoid robots...",
  "examples": [
    {
      "marque": "Boston Dynamics",
      "model": "Atlas",
      "fictional": false
    }
  ]
}
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `marque` | Yes | Manufacturer name |
| `model` | Yes | Robot model name |
| `unit` | No | Specific unit identifier |
| `fictional` | No | `true` if from film/TV/literature |

## Contributing

### Option 1: Submit via the website
Visit [systemarobotica.com/archive](https://systemarobotica.com/archive) and use the submission form.

### Option 2: Fork & PR
1. Fork this repository
2. Add your robot entry to the appropriate scheme in `taxonomy.json`
3. Submit a pull request with:
   - Robot name and manufacturer
   - Which type and scheme it belongs to
   - Brief description (optional)

### Option 3: Open an Issue
Use the [Robot Submission](../../issues/new?template=robot-submission.yml) issue template.

## License

Robot taxonomy classification system from *Systema Robotica* by Ali Ahmed, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Data contributions are public domain ([CC0](https://creativecommons.org/publicdomain/zero/1.0/)).
