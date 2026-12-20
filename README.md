<p align="center">
  <a href="https://execworld.github.io/"><img src="assets/logo.png" width="360" alt="ExecWorld"></a>
</p>

<h1 align="center">Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback</h1>

<p align="center">
  Zikai Wang, Zhilu Zhang, Zhixiong Ma, Hongzhi Zhang, Hui Li, Wangmeng Zuo<br>
  Harbin Institute of Technology
</p>

<p align="center">
  <a href="https://execworld.github.io/"><b>Project page</b></a> ·
  <a href="https://execworld.github.io/assets/ExecWorld.pdf">Paper (PDF)</a>
</p>

Given an embodied manipulation video, **ExecWorld** builds a simulation environment, configures the robot, and generates manipulation policies.

**TL;DR** In agentic real-to-sim, **effective refinement depends on how well feedback reveals flaws in prior modeling decisions.** Yet existing agents rely largely on visual checks and coarse execution signals, overlooking **modeling flaws that surface only during task execution.** **ExecWorld** analyzes which feedback matters and formalizes it at three levels, visual consistency, physical validity and task constraints, which are derived from execution and drive the agent's refinement cycle toward a world that is faithful to the video, physically valid and task-ready for robots.

## TODO

- [ ] Release the ExecWorld code in this repository **this month**.

[![ExecWorld builds a simulated world from a manipulation video and refines it through task execution.](assets/teaser.jpg)](https://execworld.github.io/)

## Citation

```bibtex
@article{execworld2026,
  title   = {ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback},
  author  = {Wang, Zikai and Zhang, Zhilu and Ma, Zhixiong and Zhang, Hongzhi and Li, Hui and Zuo, Wangmeng},
  journal = {arXiv preprint arXiv:XXXX.XXXXX},
  year    = {2026}
}
```

## Contact

[cs-zikaiwang@outlook.com](mailto:cs-zikaiwang@outlook.com)
