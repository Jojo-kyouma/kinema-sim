# kinema-sim
Language-driven physics humanoid simulator using frozen LLM and AMP models for demos, film, and motion synthesis.

## Architecture

The system treats high-level reasoning and low-level motor control as solved, static primitives, focusing compute entirely on the translation layer between them:

```
[ Natural Language Prompt ]
             │
             ▼
    ┌─────────────────┐
    │   Frozen LLM    │  (Semantic reasoning & intent)
    └────────┬────────┘
             │
             ▼
  ┌─────────────────────┐
  │   Motion Encoder    │  ◄── Trainable Bridge (Compresses complexity)
  └──────────┬──────────┘
             │
             ▼
    ┌─────────────────┐
    │   Frozen AMP    │  (Physics-compliant motor control)
    └────────┬────────┘
             │
             ▼
 [ Physics Simulation / ONNX ]
```

## Future Use Cases & Applications

Grounding movement in rigid-body dynamics and pre-trained motor policies guarantees physical reliability—making it viable for real-world visualization where anatomical and mechanical accuracy matter.

Once coupled with rendering pipelines, a language-driven physics simulator can replace expensive motion-capture setups across any domain requiring reliable human body visualization:

- **Filmmaking & Pre-visualization:** Rapidly blocking out scenes, stunts, and character interactions directly from script descriptions.
- **Advertising & Commercials:** Generating dynamic human product interactions and lifestyle scenarios on demand.
- **Instructional & Technical Demos:**
  - *Mechanical & Repair:* Visualizing tool handling, and assembly sequences.
  - *Physiotherapy & Anatomy:* Demonstrating targeted exercises, joint kinematics, and muscle activation patterns.
  - *DIY & Tutorials:* Step-by-step physical walkthroughs without filming live subjects.
