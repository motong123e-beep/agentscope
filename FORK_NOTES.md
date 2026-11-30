# Fork notes: remote-sensing adapter

This fork of [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope)
exists to host a small remote-sensing adapter used as the general-purpose backup
stack for the Knob4Seg project.

- Upstream commit at fork time: see `git log --oneline -1 --skip=1` after the
  adapter commit.
- Adapter: `examples/remote_sensing/` — metadata, VQA, detection, segmentation
  and GIS tool wrappers; all model calls go through HTTP services.
- The remote-sensing baseline remains
  [Earth-Agent](https://github.com/opendatalab/Earth-Agent); this fork is not a
  replacement, only an orchestration/evaluation backup.
- Segmentation model: [Knob4Seg](https://github.com/motong123e-beep/Knob4Seg).

No model weights or Knob4Seg core code are stored here.
