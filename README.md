# **CS 495 - Multi-User Physiological Computing**

This repository represents a semester long project for CS 495 at The University of Alabama during Fall 2026. The repository is forked from a previous semester's work. The original README can be found in [the archive](archive/flyworld/README.md).

**Project team members:** Trenton Ottman, Zara Ahmed, James Adler, Ansel Stinnett, and Jackson Wallace.

**Project stakeholder:** Dr. Chris S. Crawford

## Project Goal 

The goal of this project is to develop a web-based, real-time multiplayer game controlled by physiological input devices. The game takes heavy inspiration from the existing Pico Park, and our version is called Physio Park. We have accomplished our aim to have a full set of five levels at the end of the semester. The game is designed to provide an engaging and accessible experience that allows K-12 students to participate with minimal technical or gameplay experience. 

## Project Status & Delivery

Previous work has established a single-player experience using a physiological input device. This project extends that work by developing a real-time multiplayer experience capable of supporting multiple physiological input devices simultaneously.

The project involves five levels utilizing the Phaser Typescript framework. Documentation has been completed regarding the game design, technical architecture, and technologies required to support the multiplayer experience. It is possible to create both public and private lobbies with a controlled maximum player amount. Local testing can be done using localhost:5173, but this project is also deployed on Google Cloud. The main game is Physio Park which hosts 2-8 players. The levels were made with LDTK and parsed for quick testing and edits.

It is teamwork-based co-op game. It involves timed movements, platforming, moving surface toggles, and player interaction through stacking. It is currently hosted on [Google Cloud](https://cs495-multiuserphysiogaming-iteration1-231223644907.us-central1.run.app/).

## Major Features

Known major features of the finished project currently include:
- **Browser-based:** The game can be played directly in a web browser.
- **Multiplayer:** Supports 2–8 players using physiological input devices simultaneously.
- **Physiological input:** Uses forearm muscle activity as the primary gameplay input.
- **Real-time interaction:** Supports real-time communication and interaction between players.
- **Classroom accessibility:** Designed to be approachable and engaging for K-12 students in a classroom environment.
- **Five levels:** Utilizes simple platforming and cooperative puzzle-solving for a minimum of two players up too 8 players.
- **Lobby Creation:** Supports public and private lobbies with default & user-entered display names.

## Project Management

The project is managed through [this repository](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming) and the associated [GitHub Project](https://github.com/users/TrentonOttman/projects/1).

Group communication is done by text message, Teams, Discord, and in-person.

## Documentation — Handoff

**Recipient:** Dr. Crawford has informed us our hand-off will be directed to Simeon Herrod & Daniel Zheng following the conclusion of this semester. Our team has met with these two students and informed them of current progress and future plans. They have been added to this repository.

Durable documentation intended for users, sponsors, future developers, deployers, and maintainers lives under [`docs/`](docs/):
- [Final Demo Video](https://bama365-my.sharepoint.com/:v:/g/personal/zaahmed_crimson_ua_edu/IQChKP4gpxByRbGoqHylZm5bASne-Pb1y_t_Vkm2GvJ2VqU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=R0RxaO)
- [Development Guide](docs/development-guide/)
- [User Guide](docs/user-guide/)
- [Deployment Guide](docs/deployment-guide/)
- [Testing Plan](docs/testing/test-plan.md)
- [Project Handoff FAQ](docs/faq/)
- [Security](docs/security/)
- [Decisions](docs/decisions/)
- [Investigations](docs/investigations/)
- [Recommendations](docs/recommendations/)

## Course / Process Records
Semester-specific records live under [`course/`](course/):
- presentation PDFs under `course/presentations/`
- iteration planning, review, and retrospective documents under `course/iterations/iteration-N/`

These records remain in version control for grading/history but are separate from the handoff documentation set. Formal stand-ups are GitHub Issues/comments, not Markdown files.

## Testing

Currently, no testing procedure has been set up beyond running _npm test_ and manual gameplay testing.

## Iteration Submission Tags

- `iteration-1-submission`
- `iteration-2-submission`
- `iteration-3-submission`

## Known Limitations and Future Work
Current project limitations are documented under the [`PROBLEM`](course/iterations/iteration-3/retrospective.md#problem) heading of the [Sprint 3 Retrospective](course/iterations/iteration-3/retrospective.md), while planned future work is listed under [`CHANGE`](course/iterations/iteration-3/retrospective.md#change).