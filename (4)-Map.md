# Overview
All of the constants in robot code are to be held in a JSON configuration file named `cfg.json`. Constants include port numbers, PID values, field distances, and more. The robot code accesses the configuration file at runtime.

# Explanation
When code is deployed, two artifacts are sent over to the RoboRIO: `FRCUserProgram.jar` and `cfg.json`.

When `FRCUserProgram.jar` is run, the modules' map classes parse the configuration file in their constructors to assign values to their fields. The modules' map classes expect the configuration file structure to follow the module structure and the module map classes' field structure as shown in examples below.

# Example 1
Example Module Structure:
```
 └── robot                     
   ├── mechanism (map = MechanismMap.java)
   │   ├── arm (map = ArmMap.java)
   │   └── leg (map = LegMap.java)
   ├── drive (map = DriveMap.java)
   │   └── bipedal (map = BipedalMap.java)
   └── oi (map = OIMap.java)
```

Resulting JSON Structure:
```
{
    "MechanismMap": {
        "ArmMap": {},
        "LegMap": {}
    },
    "DriveMap": {
        "BipedalMap": {}
    },
    "OIMap": {}
}
```

---

This shows the top level structure of the map and its components, however the map is obviously incomplete without the actual constants to be stored. A real map holds its constants in `"components"` blocks. Below is an example of a configuration file with example values and one of the module map classes. 

# Example 2

Example Map File:

*ArmMap.java*
```
public class ArmMap extends MechanismMap {
    public int armConstant1;
    public int armConstant2;
}
```

```
{
    "components": {},
    "MechanismMap": {
        "ArmMap": {
            "components": {
                "armConstant1": 1,
                "armConstant2": 2
            }
        },
        "LegMap": {
            "components": {
                "legString1": "foo",
                "legString2": "bar"
            }
        },
        "components": {}
    },
    "DriveMap": {
        "BipedalMap": {
            "components": {
                "walkingSpeed": 1.23,
                "motorPortNum": 0
            }
        }
        "components": {}
    },
    "OIMap": {
        "components": {
            "buttonPort": 0,
            "joystickPort": 1
        }
    }
}
```

---
