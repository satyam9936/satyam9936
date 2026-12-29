<!-- Profile README for @satyam9936 -->

<div align="center">
  <img src="./assets/satyam-profile-banner.svg" width="100%" alt="Animated green 3D-style profile banner for Satyam Rastogi" />
</div>

<p align="center">
  <img src="./assets/viper.gif" width="100%" alt="Animated Viper artwork from Valorant" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=39D353&center=true&vCenter=true&width=820&lines=Full-Stack+Web+Development;AI+Applications+and+Computer+Vision;Blockchain+and+Web3;DevOps+and+System+Deployment" alt="Full stack development, AI, computer vision, blockchain, Web3, and DevOps" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/satyam-rastogi9936/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://newportfolio-opal-one.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:satyamrastogi9936@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-39D353?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/satyam9936"><img src="https://img.shields.io/badge/GitHub-Projects-000000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub projects"/></a>
</p>

## Talk to my projects

<p align="center">
  <a href="https://satyam9936.github.io/satyam9936/talk/"><img src="./assets/talk-button.svg" width="100%" alt="Talk to my projects: open my AI voice agent" /></a>
</p>

## What I build

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🌐 Full-stack applications</h3>
      <p>Responsive web apps and SaaS projects using React, Next.js, Node.js, Express, TypeScript, PostgreSQL, Prisma, and MongoDB.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 AI and computer vision</h3>
      <p>AI-powered apps, generative media workflows, image processing, and video analysis with Python, OpenCV, and machine learning tools.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⛓️ Blockchain and Web3</h3>
      <p>Exploring Ethereum, Solana, Solidity, smart contracts, token projects, and wallet integrations.</p>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ DevOps and deployment</h3>
      <p>Learning and applying containerized workflows, cloud services, and deployment practices for web projects.</p>
    </td>
  </tr>
</table>

## Selected projects

| Project | What it does |
|:--|:--|
| [Pixovoid](https://github.com/satyam9936/pixivoid) | Generative-media SaaS for creating images and videos, with a React frontend, Express API, PostgreSQL, Prisma, and MinIO. |
| [VedaAI](https://github.com/satyam9936/VedaAI) | AI assessment project. |
| [Football Analysis AI Platform](https://github.com/satyam9936/Football-Analysis-AI-Platform) | Detects and tracks players, referees, and the ball, with team assignment and match analytics. |
| [Advanced Lane Finding](https://github.com/satyam9936/AI-Powered-Lane-Detection-System-for-Autonomous-Driving-) | Computer vision pipeline for lane detection, perspective transformation, and vehicle position estimates. |

## About me

I’m Satyam Rastogi, a developer interested in building across the frontend, backend, AI, and blockchain. I enjoy learning by turning ideas into working projects and improving them through hands-on development.

- 🔭 **Focus:** full-stack development, blockchain, and DevOps
- 🌱 **Learning:** Python, data structures and algorithms, Solana, Ethereum, and Solidity
- 🤝 **Interested in:** web apps, AI projects, and blockchain collaborations
- 📫 **Contact:** [satyamrastogi9936@gmail.com](mailto:satyamrastogi9936@gmail.com)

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

## Toolbelt

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,ts,react,redux,nextjs,nodejs,express,mongodb,postgres,prisma,html,css,python,cpp,java,rust,solidity,docker,aws,azure,opencv,pytorch&theme=dark&perline=8" alt="JavaScript, TypeScript, React, Redux, Next.js, Node.js, Express, MongoDB, PostgreSQL, Prisma, HTML, CSS, Python, C++, Java, Rust, Solidity, Docker, AWS, Azure, OpenCV, and PyTorch" />
</p>

<p align="center">
  <b>Web3:</b> Solana · Ethereum · Solidity · Alchemy<br>
  <b>AI:</b> AI applications · Computer vision · OpenCV · PyTorch<br>
  <b>Cloud:</b> DevOps · System deployment · Docker · AWS · Azure
</p>

## GitHub activity

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=satyam9936&show_icons=true&bg_color=000000&title_color=39D353&text_color=C9D1D9&icon_color=39D353&border_color=238636" alt="Satyam's GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=satyam9936&layout=compact&bg_color=000000&title_color=39D353&text_color=C9D1D9&border_color=238636" alt="Most used languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=satyam9936&background=000000&ring=39D353&fire=39D353&currStreakLabel=39D353&sideLabels=39D353&dates=7A8F80&currStreakNum=F0FDF4&sideNums=F0FDF4&stroke=238636" alt="GitHub contribution streak" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Streak%20goal-105%20days-39D353?style=for-the-badge&labelColor=000000" alt="GitHub streak goal: 105 days" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/satyam-rastogi9936/">Connect with me on LinkedIn</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/satyam9936/satyamReadme/output/github-snake-dark.svg" alt="Animated GitHub contribution snake" width="100%" />
</p>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:39D353,45:0E4429,100:000000&height=120&section=footer" width="100%" alt="Green wave footer" />
  <p><b>Building useful software with AI, computer vision, and Web3.</b><br />
  <a href="mailto:satyamrastogi9936@gmail.com">Let's connect</a></p>
</div>
