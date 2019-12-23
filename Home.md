Welcome to the Reinforcement-Learning-for-Bioprocesses wiki!

The project explores the efficacy of different reinforcement learning algorithms for the purpose of continuous, single-input-multiple-output (SIMO) bioprocess optimisation or control, as simplified under discrete time and table look up. The dynamic system is defined as follows:

![](https://github.com/mawbray/Reinforcement-Learning-for-Bioprocesses/blob/master/System.png)

Where the state of the system, S is distributed as biomass, X and nitrate, N concentration. FNin describes the range of controls available to the agent.

The objective function of the agent is a waste minimisation function and therefore, rewards can only be allocated at the end of each run. As a result, all updates are completed offline. 

The reward allocated to action at time t was assigned as follows:

![](https://github.com/mawbray/Reinforcement-Learning-for-Bioprocesses/blob/master/Variational_Time_Backallocatio.png)

![](https://github.com/mawbray/Reinforcement-Learning-for-Bioprocesses/blob/master/ObjectiveFunc.png)

(T is the terminal time). Here, the project considers SARSA (1), Q Learning (2) and Monte Carlo Learning (3). The training curves for each are displayed below:
### 1)
![](https://github.com/mawbray/Reinforcement-Learning-for-Bioprocesses/blob/master/SARSA.png)

### 2)
![](https://github.com/mawbray/Reinforcement-Learning-for-Bioprocesses/blob/master/QLearning.png)
### 3)
![](https://github.com/mawbray/Reinforcement-Learning-for-Bioprocesses/blob/master/MonteCarlo.png)

SARSA and Q Learning suffer because the temporal credit assignment rule implemented (as detailed above) causes destabilisation of the state-action value function. Monte Carlo Learning outperforms the other two algorithms because it applies a variable learning rate and updates on the basis of experienced return, helping to stabilise the agents estimation of the state-action value function. As such, temporal credit assignment approaches should avoid discounting with respect to time and allocate reward on the basis of action quality (e.g. the variational derivative)