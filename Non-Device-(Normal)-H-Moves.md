One Attacker 
```json
{
    "dogbend": {
        "moveData": {
            "targetPart": "pussy",
            "usingPart": "penis",
            "category": "lewd",
            "name": "dogbend"
        },
        "victim": {
            "animId": "hm_dogbend_victim",
            "animDuration": 1.5,
            "yOffsetAdjustBones": [
                "waist",
                "stomach"
            ]
        },
        "attacker": {
            "animId": "hm_dogbend",
            "animDuration": 1.5,
        },
        "sounds": [
            {
                "t": 0.5,
                "soundId": "juice_splash"
            }
        ]
}
```

Two Futa/Male Attackers sharing one girls mouth+pussy
```json
{
"Share_girl": {
        "moveData": {
            "category": "lewd",
            "usingPart": "penis",
            "targetPart": "pussy"
        },
        "victim": {
            "animId": "2share_victim",
            "animDuration": 18.5,
            "yOffsetAdjustBones": [
                "waist",
                "head"
            ]
        },
        "attacker": {
            "animId": "2share1", (blender animation name)
            "animDuration": 18.5,
            "usingPart": "penis",
            "targetPart": "pussy",
            "yOffsetAdjustBones": [
                "waist",
                "stick"
            ]
        },
        "attacker2": {
            "animId": "2share2",
            "animDuration": 18.5,
            "usingPart": "penis",
            "targetPart": "mouth",
            "yOffsetAdjustBones": [
                "waist",
                "stick"
            ]
        }
    }
}
```

One Attacker (ALL possible attributes)
```json
{
    "dogbend": {
        "moveData": {
            "targetPart": "ass|breast|mouth|penis|pussy|stomach" (pick one)
            "usingPart": "penis",
            "category": "lewd|humil", (lewd increases arrousal, humil lowers health)
            "name": "dogbend",
            "disabled": true|false (remove the move from the game)
        },
        "victim": {
            "animId": "hm_dogbend_victim",
            "animDuration": 1.5,  (play rate, 1.5 is 1.5x speed
            "yOffsetAdjustBones": [
                "waist",
                "stomach"
            ]
        },
        "attacker": {
            "animId": "hm_dogbend",
            "animDuration": 1.5,
            "reqFlags": ["IS_MOD_CHAR", "IS_BOSS"] (optional limitation to certain unit_data tags, i.e. 4 legged animations won't work nicely with humans and hovering units shouldnt be able to fuck with feet)
        },
        "sounds": [
            {
                "t": 0.5,
                "soundId": "juice_splash"
            }
        ]
}
```