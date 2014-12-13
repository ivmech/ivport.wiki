Ivport can be controlled with directly using Raspberry Pi's GPIO capabilities. GPIO states is changed with using GPIO libraries or low level programming.

| Camera   | Enable 1 | Enable 2 | Selection |
| -------- |:--------:|:--------:|:---------:|
| Camera 1 |     0    |     1    |     0     |
| Camera 2 |     0    |     1    |     1     |
| Camera 3 |     1    |     0    |     0     |
| Camera 4 |     1    |     0    |     1     |
| No Camera|     1    |     1    |     X     |
|  Error   |     0    |     0    |     X     |