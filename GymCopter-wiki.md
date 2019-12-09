I'm using this wiki to track my progress in using [gym-copter](https://github.com/simondlevy/gym-copter) with various Reinforcement Learning algorithms. So far I've got a very simple example working, with classic [Q-Learning](https://en.wikipedia.org/wiki/Q-learning).  To replicate my results, you'll of course need to clone the [gym-copter](https://github.com/simondlevy/gym-copter) repository (if you haven't already done that), and then clone and install my [OpenAI-Gym-Hacks](https://github.com/simondlevy/OpenAI-Gym-Hacks) repository.  

Following the convention in [OpenAI Gym](https://gym.openai.com), I'm using version numbers for different stages of development of the GymCopter environment.  To get a very simple example working quickly, Version 0 (in the <b>v0</b> folder) is a trivial environment with just:
* One state
* Two actions (motors fully on or fully off)
* A reward based on altitude achieved during a ten-second episode.    
  
Obviously, the best action in this game is to keep the motors on.  Any Q-table with a higher value in the second column (motors on) than the first (motors off) will implement this strategy.  The
[v0-test](https://github.com/simondlevy/gym-copter/blob/master/v0/v0-test.py) script illustrates this fact.  If you run this script without any command-line arguments, it will use a simple Q-table ```[[0,1]]``` to make the copter climb rapidly.