No Attackers
One Device (minimal json)

```json
{
    "sybian_vibe": {
        "moveData": {
            "category": "lewd",
            "usingPart": "device",
            "targetPart": "pussy"
        },
        "victim": {
            "animId": "h_sybian_victim",
            "animDuration": 2
        }
    }
}
```

No Attackers
One Device (all properties)

```json
{
    "sybian_vibe": {
        "moveData": {
            "category": "lewd|humil", (lewd increases arrousal, humil lowers health)
            "usingPart": "device",
            "targetPart": "ass|breast|mouth|penis|pussy|stomach" (pick one)
            "disabled": true|false (remove the move from the game)
        },
        "victim": {
            "animId": "h_sybian_victim", (victim animation from blender three.js)
            "animDuration": 2.4 (play rate, 1.0 is 1x speed 2.4 is 2.4x speed),
            "reqFlags": ["IS_MOD_CHAR", "IS_BOSS"] (optional limitation to certain unit_data tags, i.e. 4 legged animations won't work nicely with humans and hovering units shouldnt be able to fuck with feet)
        },
       "sounds": [
            {
                "t": 0.2,
                "soundId": "crunch|hit_impact|juice_splash|slap"
            },
            {
                "t": 0.55,
                "soundId": "juice_splash",
                "chance": 0.2 (probability it will happen 1 is 100% or just remove the field)
            },
            {
                "t": 0.9,
                "soundId": "juice_splash",
                "chance": 0.1
            }
        ]
    }
}
```


"pillory_stuffing": {
		"moveData": {
			"category": "lewd",
			"usingPart": ["device", "penis"],  (The attacker is required to have both device and penis)
			"targetPart": "mouth",
			"requireDevice": "pillory"
		},
		"victim": {
			"animId": "pillory_stuffing_victim",
			"animDuration": 0.7,
			"ikChains": {
				"leftHand": {
					"targetSkeleton": "device",
					"targetBone": "hand_L"
				},
				"rightHand": {
					"targetSkeleton": "device",
					"targetBone": "hand_R"
				},
				"leftLeg": {
					"disabled": true
				},
				"rightLeg": {
					"disabled": true
				}
			}
		},
		"attacker": {
			"animId": "pillory_stuffing",
			"animDuration": 0.7,
			"targetPart": "mouth",
		}
	},