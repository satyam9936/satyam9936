# Notes on how AI works

What I have learned about computer vision, retrieval and memory. [Back to my profile](https://github.com/satyam9936)

## CNNs and computer vision

Computer vision lets software interpret images and video: for example, identifying objects, segmenting a scene, or tracking players across frames. A CNN learns visual features with small filters. Early layers often respond to simple edges and textures; later layers combine those features into shapes and task-specific predictions.

A **3D CNN** applies each filter across time as well as image height and width. With a video clip as input, it can learn appearance and motion patterns together. Pooling reduces the feature volume, and a prediction head maps the learned features to labels or detections.

<p align="center">
  <img src="./assets/cnn-3d-architecture.svg" width="100%" alt="3D-style CNN architecture: video frames pass through 3D convolution and pooling feature volumes before a prediction head" />
</p>

```mermaid
flowchart LR
    A[Video frames<br/>time × height × width × channels] --> B[Normalize / sample clip]
    B --> C[Conv3D + activation]
    C --> D[Pool3D]
    D --> E[Conv3D feature volumes]
    E --> F[Global pooling]
    F --> G[Classification / detection head]
```

### How my computer-vision projects work

This diagram summarizes the public workflows in [Football Analysis AI](https://github.com/satyam9936/Football-Analysis-AI-Platform) and [Advanced Lane Finding](https://github.com/satyam9936/AI-Powered-Lane-Detection-System-for-Autonomous-Driving-): detect and track objects in match footage, or calibrate a camera and estimate lane geometry from road images.

<p align="center">
  <img src="./assets/computer-vision-pipelines.svg" width="100%" alt="Computer vision project architecture for football video analysis and road lane detection" />
</p>

## CRAG, short-term memory, and long-term memory

**CRAG** means Corrective Retrieval-Augmented Generation. After retrieval, a lightweight evaluator checks whether the found passages are useful. Strong evidence is refined for the answer; weak or incomplete evidence triggers corrective retrieval, such as rewriting the query or searching another source. The answer is then generated from the improved evidence. CRAG helps recover from poor retrieval; it does not guarantee that a model’s answer is correct.

- **STM (short-term memory):** the active thread’s recent messages, tool results, and current task state. It gives the agent continuity during one conversation. A checkpointer can persist that thread state between turns.
- **LTM (long-term memory):** selected durable facts or preferences kept across separate conversations, often in a database or searchable store. The agent retrieves only memories relevant to the current request.

```mermaid
flowchart TD
    Q[User question] --> S[Load STM<br/>thread context]
    Q --> R[Retrieve relevant LTM<br/>documents or memories]
    S --> E[CRAG retrieval evaluator]
    R --> E
    E -->|Useful evidence| X[Refine and keep relevant passages]
    E -->|Weak or missing evidence| C[Correct retrieval<br/>rewrite query / search another source]
    C --> X
    X --> G[Generate answer from evidence + STM]
    G --> V[Check answer and cite sources]
    V --> A[Respond]
    A --> U[Update STM for this thread]
    A -. durable, appropriate fact .-> L[Store in LTM for future threads]
```

In an AI system, these pieces have different jobs: **STM keeps the current conversation coherent; LTM brings back useful context later; CRAG checks and repairs retrieved evidence before generation.** Store durable user memories selectively and follow the product’s privacy and retention rules.

References: [CRAG paper](https://arxiv.org/abs/2401.15884) · [LangGraph memory and persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
