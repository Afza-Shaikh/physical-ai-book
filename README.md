# Physical AI & Humanoid Robotics

Welcome to the "Physical AI & Humanoid Robotics" textbook website. This comprehensive resource covers the integration of artificial intelligence with physical robotic systems, focusing on humanoid robots that can perceive, understand, and interact with the world.

## Textbook Modules

This textbook is organized into four comprehensive modules:

### Module 1: ROS 2 – Robotic Nervous System
- Core ROS 2 concepts and communication patterns
- Node architecture and message passing
- Integration of AI algorithms with robot systems

### Module 2: Digital Twin – Gazebo & Unity
- Photorealistic simulation and synthetic data generation
- Physics-based modeling and environment creation
- Sensor simulation and human-robot interaction

### Module 3: AI Robot Brain – NVIDIA Isaac & Nav2
- Advanced perception systems and Visual SLAM
- Navigation and path planning for humanoid robots
- Hardware-accelerated AI processing

### Module 4: Vision-Language-Action (Capstone Humanoid)
- Integration of vision, language, and action systems
- Complex humanoid robot behaviors
- Capstone project combining all concepts

## Learning Approach

This textbook takes a progressive approach:
1. **Foundation**: Understanding core concepts and tools
2. **Integration**: Connecting different system components
3. **Application**: Applying concepts to real-world scenarios
4. **Synthesis**: Creating complete robotic systems

## Target Audience

This textbook is designed for:
- AI students with Python background
- Robotics enthusiasts and professionals
- Researchers in embodied AI
- Engineers developing robotic systems

## Technical Requirements

- Basic Python programming knowledge
- Understanding of fundamental robotics concepts
- Access to a computer capable of running simulation software
- Familiarity with Linux command line (helpful but not required)

## Getting Started

Begin with Module 1 to build a solid foundation in ROS 2 concepts, then progress through each module sequentially to build comprehensive understanding of AI-powered humanoid robotics.

## Contributing

This textbook is an evolving resource. Feedback and contributions are welcome to improve the content and learning experience for all students.

---

*Part of the hackathon-ai-book project - Building the next generation of AI-robotics educational resources.*

## Development

This website is built using [Docusaurus](https://docusaurus.io/), a modern static website generator.

### Installation

```bash
yarn
```

### Local Development

```bash
yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

### Build

```bash
yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

### Deployment

Using SSH:

```bash
USE_SSH=true yarn deploy
```

Not using SSH:

```bash
GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.
