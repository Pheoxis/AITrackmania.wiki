# Changelog
1. Added TQC
2. Added n-step learning
3. Changed plugin, added track info
4. Added attention
5. Changed config structure to more visible
6. Cosine annealing learning rate scheduler with restarts
7. Worker wandb logging (information of each episode, for example race progress and run reward)
8. Added wandb gradient logging
9. Added seed to make experiments more reproducible
10. Improved reward recording (gaussian smoothing, cubic spline interpolation and spacing)
11. Added gamepad controls mapping
12. Added weight decay
13. Added crash penalty from vgamepad's motors
14. Added reward trajectory and track info plotting
15. Added rewards for checkpoints and laps
16. Reward scaling (for stability of learning)
17. Added steps without reward oscillator

# To do/ ideas for future improvement:
1. Test TQC
2. Test N-step learning
3. Test and tinker with model input (for example add angle between car and track trajectory)
4. Add VAE or sth like DreamerV3 even
5. Add conv1d for track info
6. Improve GPU usage (during training on my RTX 4090 i have only 20% usage)
7. Liquid Networks?
8. Add player's replays to replay buffer