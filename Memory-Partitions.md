| Start | End | Description |
|:---:|:---:|---|
| $00000 | $00FFF | Working memory. Assume this will be set to garbage after a subroutine call. |
| $01000 | $04FFF | Long-term program memory. |
| $05000 | $06FFF | OS memory. Writing to this section will likely result in OS instability. |
| $07000 | $07FFF | Reserved for stack. If the stack grows larger than $FFF values, it will run into OS memory. |
| $08000 | $13FFF | Video memory. Bytes written here are directly shown on screen. Pixels are in RGB24 format. |
| $14000 | $14000 | VSync register. 1 while drawing, 0 otherwise. |
| $14001 | $14001 | Frame counter register. Increments at the end of every frame. |
| $14002 | $15FFF | Unused - reserved. |
