# Video Streaming Application - Onboarding Quest

Welcome to the team! 🎉 This repository contains a complete onboarding quest that guides you through building a full-stack video streaming application.

## Repository Structure

This repository uses git submodules to organize the learning content:

- **[`challenge/`](https://github.com/esonti-ds/onboarding-challenge.git)**: Contains quest instructions and learning materials
- **[`solution/`](https://github.com/esonti-ds/onboarding-solution.git)**: Contains progressive working solutions for each quest

## Quick Start

```bash
# Clone with submodules
git clone --recursive https://github.com/esonti-ds/onboarding-quest.git

# Or if already cloned
git submodule update --init --recursive

# Start with Quest 1
git checkout quest-1
cd challenge/quest-1-infrastructure/
cat challenge.md
```

## Quest Tags

Each tag represents a complete learning checkpoint:

| Tag | Description | Challenge | Solution |
|-----|-------------|-----------|----------|
| `quest-1` | Infrastructure setup | Database design | PostgreSQL + Docker |
| `quest-2` | API definition | Protocol Buffers | gRPC schemas |
| `quest-3` | Backend development | Go server | Clean architecture |
| `quest-4` | Frontend foundation | Flutter web | Full-stack app |
| `quest-5` | Video streaming | HTML5 player | Complete streaming |
| `quest-6` | Production ready | Deployment | Production config |

## Development Workflow

### For Students/New Developers

```bash
# Start a quest
git checkout quest-1
git submodule update --recursive

# Work on the challenge
cd challenge/
# Follow instructions in quest-N-*/challenge.md

# Compare with solution
cd ../solution/
docker-compose up
```

### For Instructors

```bash
# Create a development branch from any quest
git checkout -b feature/quest-3-improvements quest-3

# Make changes to challenges or solutions
# Commit and push
git push origin feature/quest-3-improvements
```

## Tech Stack

- **Frontend**: Flutter Web with Material Design
- **Backend**: Go with gRPC + HTTP file server  
- **Database**: PostgreSQL
- **Video Streaming**: HTML5 Video Player
- **Containerization**: Docker & Docker Compose
- **Architecture**: Clean Architecture, Repository Pattern

## Learning Outcomes

By completing these quests, developers will:
- Master microservices architecture
- Learn gRPC API development  
- Understand video streaming implementation
- Practice containerization with Docker
- Experience full-stack development workflow
- Apply clean architecture principles

## Repositories

- **Challenge Repository**: [https://github.com/esonti-ds/onboarding-challenge.git](https://github.com/esonti-ds/onboarding-challenge.git)
- **Solution Repository**: [https://github.com/esonti-ds/onboarding-solution.git](https://github.com/esonti-ds/onboarding-solution.git)
- **Main Quest Repository**: [https://github.com/esonti-ds/onboarding-quest.git](https://github.com/esonti-ds/onboarding-quest.git)

## Support

- 📚 Check the `challenge/docs/` directory for additional resources
- 🔍 Review solution code for reference implementations
- 💬 Ask team members for guidance
- 🐛 Create issues for quest improvements
