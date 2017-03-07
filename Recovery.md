[Previous Section: DI](https://github.com/sherman5/MeleeModdingLibrary/wiki/DI)

## Contents

* [Overview](https://github.com/sherman5/MeleeModdingLibrary/wiki/Recovery#overview)  
* [Background Knowledge](https://github.com/sherman5/MeleeModdingLibrary/wiki/Recovery#background-knowledge)  
* [General Recovery](https://github.com/sherman5/MeleeModdingLibrary/wiki/Recovery#general-recovery)  
* [Falcon Recovery](https://github.com/sherman5/MeleeModdingLibrary/wiki/Recovery#falcon-recovery)  
* [Marth Recovery](https://github.com/sherman5/MeleeModdingLibrary/wiki/Recovery#marth-recovery)  
* [Spacie Recovery](https://github.com/sherman5/MeleeModdingLibrary/wiki/Recovery#spacie-recovery)  
* [Creating the Program](https://github.com/sherman5/MeleeModdingLibrary/wiki/Recovery#creating-the-program)  
* [Next Section](https://github.com/sherman5/MeleeModdingLibrary/wiki/Recovery#next-section)  

## Overview

This is by far the most complicated portion of the AI. Here we will create recovery flowcharts for Falco, Fox, Marth, and Falcon. There will be a generic flowchart for recovering close to the stage (double jumping back). 

## Background Knowledge

[switch statement](https://www.tutorialspoint.com/cprogramming/switch_statement_in_c.htm)

## General Recovery

The main logic for recovery looks like:

```
Logic recoveryLogic = 
{
    {&recoverySituation, .arg1.u = 2},
    {&recover, .arg1.p = &cpuPlayer}
};


void recover(AI* ai)
{
    setGlobalVariables(ai);

    if (!closeRecovery(ai))
    {
        switch (rInfo.character)
        {
            case FALCO_ID:
            case FOX_ID:
                spacieRecovery(ai);
                break;
            case MARTH_ID:
                marthRecovery(ai);
                break;
            case FALCON_ID:
                falconRecovery(ai);
                break;
        }
    }
}
```

Whenever the AI is in a "recovery situation" (offstage and not in hitstun) it calls the `recover` function. This function first sets up some global variables for all functions related to recovery to use. Then it checks if it is close enough to double jump back - this is character independent. If it is not able to jump back then it calls a character specific recovery.

The global variables are stored in a struct called `rInfo`:

```
typedef struct
{
    Point ledge;
    Point coords;
    float abs_x;
    float dist;
    bool leftSide;
    float stageDir;
    u32 jumps;
    u32 character;
    s32 horizJump, vertJump;
    s32 charHeight;

} RecoveryInfo;

RecoveryInfo rInfo = {0};
```

It is very important to [initialize this variable](https://github.com/sherman5/MeleeModdingLibrary/wiki/Debugging#initialize-non-static-global-variables) since it is not static. It contains all of the relevant information for recovering. Even though all this information is already available, it is worth taking a little extra space in the beginning to have the info readily available for all recovery functions. Here it the function that updates it:

```
void setGlobalVariables(AI* ai)
{
    rInfo.ledge.x = _gameState.stage.ledge.x;
    rInfo.ledge.y = _gameState.stage.ledge.y;

    rInfo.coords.x = _gameState.playerData[ai->port]->coordinates.x;
    rInfo.coords.y = _gameState.playerData[ai->port]->coordinates.y;
    rInfo.abs_x = fabs(rInfo.coords.x);
    rInfo.dist = rInfo.abs_x - rInfo.ledge.x;

    rInfo.leftSide = rInfo.coords.x < 0;
    rInfo.stageDir = rInfo.leftSide ? 0.f : 180.f;

    rInfo.jumps = 2 - (u32) _gameState.playerData[ai->port]->jumpsUsed;

    rInfo.character = CHAR_SELECT(ai->port);

    rInfo.horizJump = _dj_horizontal[rInfo.character];
    rInfo.vertJump = _dj_vertical[rInfo.character];
    rInfo.charHeight = _char_height[rInfo.character];
}
```




## Falcon Recovery

## Marth Recovery

## Spacie Recovery

## Creating the Program

## Next Section

[Next Section: Defensive AI](https://github.com/sherman5/MeleeModdingLibrary/wiki/Defensive AI)
