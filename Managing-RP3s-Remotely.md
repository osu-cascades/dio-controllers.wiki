## Remote Device Management

This project required that the Raspberry Pi Setup(s) be managed remotely. The ability to deploy each setup independently of any one computer and the ability to SSH into each of the devices was essential in the success of this project. To accomplish this task we utilized two additional services: [TMUX](https://github.com/tmux/tmux/wiki) & [Remot3.it](https://www.remot3.it/web/index.html)

Tmux allows you to run a detached console session so that you can run the sensor code when you leave the immediate area that the code needs to run.

Remot3.it allows you to ssh into any device that is connected to your dashboard.