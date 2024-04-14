# v08042024

- Resolved an issue causing a match to be listed twice when two players faced off in different leagues.
- Updated the Discord.NET bot framework from 3.10 to 3.14.1, addressing the problem of large Tacview files (approximately 8mb and above) not uploading. The maximum file size for uploads is now 25mb.
- Expanded the selection of planes available to include MiG-29, J-11, Su-33. Feedback is welcome to ensure the modern set of planes is comprehensive.
- The timer update every 5 seconds for the "Match is done. Deleting this channel in 45 seconds!" message has been discontinued to minimize system load and API requests.
- Discord channels created today upon the launch of the test will now be automatically excluded from the "dev mode" that clears the database and channels upon activation (not used during normal operation.)

# Announcement: Launch of the AirCombatMatchmakerBot 24/7 Test (v04042024)

@everyone :stalin_ping~1: 

We are pleased to announce the initiation of the 24/7 testing phase for the AirCombatMatchmakerBot, a project designed to enhance the competitive scene of Digital Combat Simulator (DCS). 
This project aims to facilitate a more accessible and engaging competitive environment for both novice and veteran players. The current version, v04042024, marks a significant milestone in the project's development, introducing a range of features and functionalities to the community.

## Registration and League Participation

To participate, users are required to use the #registration channel followed #league-registration  by which becomes available upon completing the initial registration. Detailed instructions will be provided during the process.

### Key Channels for League Activities

- `#league-status`: Displays the current leaderboard, organized by ELO ratings.
- `#match-reports`: Contains reports of completed matches.
- `#challenge-channel`: Serves as a waiting queue for matching opponents.
- `#match-scheduler`: Facilitates the scheduling of matches, aiming to diversify opponent matching while allowing the playability with low player counts. Information about the current status of the matchmaking will be added shortly.
- In the future I will add feature to challenge players directly.

## Project Background and Development Status

The AirCombatMatchmakerBot project, having been in development for an extended period, is now entering a testing phase designed for continuous operation. The recent period has seen the resolution of the last known bugs, preparing the system for broader testing.
Dedicated servers provided by us do not exist yet to play the matches on. However you can use server like DCS dogfighters (arena can be decided by the both pilots, for now). In the future there will be a dedicated mission, and Lua integration for features such as automatic server instance creation and match reporting are a possibility too.

### System Design and Feedback

The bot is designed with modifiability in mind, allowing for the easy implementation of new features based on community feedback. Users are encouraged to contribute suggestions via the #suggestions channel.

### Technical and Operational Notes

- The bot has been tested properly with multiple accounts, however there is always a chance that it just breaks in the production as more users join the test.
- The ELO system currently functions solely for leaderboard organization and does not influence matchmaking, a feature set for future enhancement.
- Matchmaking seeks to prevent repetitive matches against the same opponents without considering ELO ratings.
- The bot supports future expansions, including team matches (such as 2v2, 3v3 etc) and various league types (Modern, Cold War, WW2)
- The project is at a minimal viable product stage, with extensive development planned.
- In case of significant issues, the bot may be temporarily disabled for bug fixes. Updates will be posted in this, #changelog channel and status will be communicated through the #info channel.
- Features to support player moderation are forthcoming.
- Feedback and bug reports are crucial for continuous improvement. The #bug-reports channel is available for reporting issues, which will expedite troubleshooting and resolution.

## Conclusion

We extend our gratitude to all participants for their invaluable feedback. The AirCombatMatchmakerBot project is a step towards making DCS competitive play more inclusive and dynamic, bridging the gap between individual and team-based competitive formats.

Stay tuned for further updates and enhancements. Your participation and feedback are instrumental in refining and advancing this project.

![image (2)](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/a35307c8-f33e-4d41-a8d0-de49cd8a4561)
![image (1)](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/bbb9b2fb-54f2-4fff-ae54-a4e4c6f9463d)
![image](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/3aa88079-9bb8-4aa4-b47b-8379edb51750)
![image (9)](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/6dcac8f7-0c19-4c6d-a87e-781b50033d45)
![image (8)](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/3f77ec78-b52f-4dce-b07b-be49602a3589)
![image (7)](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/ed27cc6e-5392-4de7-9367-bad1a4417333)
![image (6)](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/96997f6b-8a75-438f-8318-b35db74837f3)
![image (5)](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/05587db9-36a4-444d-83e4-bd531e4409f0)
![image (4)](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/07b10caa-dca1-483f-be7a-81cdcce0dda5)
![image (3)](https://github.com/Miksuu/AirCombatMatchmakerBot/assets/39275678/ab3d840f-e402-4f4d-800b-456f568e9efa)