[Previous Section: Teching](https://github.com/sherman5/MeleeModdingLibrary/wiki/Teching)

## Overview

The next step is adding DI. The basic logic behind this is two-fold. First, the AI will try to determine if it should combo-di or survival-di, this is based off the percent that the AI is currently at. Next, the AI will determine the angle of DI based on the character orientation.

## Background Knowledge

[Accessing Game Data](https://github.com/sherman5/MeleeModdingLibrary/wiki/Accessing-Game-Data)

## DI logic

The header file for `DI.c` will look like:

```
void hitDI(AI* ai);
void throwDI(AU* ai);
void stopThrowDI();
```

The first two functions are called when the cpu is hit by a move or thrown. Unfortunately, the nature of DI'ing a throw is a little strange, and so we need another function to detect once its possible to stop DI'ing for the throw. DI'ing the hit it more simple: right before hitlag ends we input a direction for a single frame.

```
Logic hitDiLogic = 
{
    {&hitlagFrames, .arg1.u = 2, .arg2.u = 1},
    {&hitDI, .arg1.p = &cpuPlayer}
};
```

hitDiLogic` says to call `hitDI` when player 2 has one frame of hitlag remaining.

```
void hitDI(AI* player)
{
    float knockback = getKnockBackAngle(player->port);
    float percent = _gameState.playerData[player->port]->percent;

    float comboProb = 120.f - (percent * percent / 400.f) * 7.f;
    comboProb = fmin(comboProb, 100.f);
    comboProb = fmax(comboProb, 10.f) / 100.f;

    SET_HIT_DI_DIR(chance(comboProb) ? 
        getComboDI(player, knockback) : getSurvivalDI(player, knockback));

    addMove(player, &_mv_hitDI);
}
```

This is the function for DI'ing all hits. First we need to know the percent and knockback angle of the move the AI was hit with. Then we calculate the percent chance we combo DI. This is based only on the current percent of the AI. We then normalize it so it is between 0 and 1. Then the direction of DI is set based on the this probability. `_mv_hitDI` is one frame so it is not necessary to have any clean up logic.

Logic throwDiLogic =
{
    {&actionStateEq, .arg1.u = 2, .arg2.u = _AS_CaptureWaitLw},
    {&throwDI, .arg1.p = &cpuPlayer}
};

Logic stopThrowDiLogic = 
{
    {&breakoutFrame, .arg1.u = 2, .arg2.u = 0},
    {&stopThrowDI, .arg1.p = &cpuPlayer}
};
```

` `throwDiLogic` says to call `throwDI` when player 2 is currently being grabbed.


## Creating the Program

[DI.c](https://github.com/sherman5/MeleeModdingLibrary/blob/master/tutorials/DI/DI.c) contains most of the new code in this program.

The full code is [here](https://github.com/sherman5/MeleeModdingLibrary/tree/master/tutorials/DI). Run the standard `wiimake` command to build the iso.

## Possible Expansions

This current method of DI is very simple, but the structure allows for something much more complex. Try incorporating stage positioning into the combo/survival DI decision. Also try using the knockback angle to calculate a more optimal angle of DI. 

## Next Section

[Next Section: Recovery](https://github.com/sherman5/MeleeModdingLibrary/wiki/Recovery)
