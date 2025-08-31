<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Summer_of_Code_logo_%282021%29.svg/2560px-Google_Summer_of_Code_logo_%282021%29.svg.png" alt="Google Summer of Code Logo" />
</p>

# GSoC 2025: Extending SweetCam IP Camera Honeypot

## Personal Information

- **Name**: Olha Patsyienko
- **GitHub**: [@cinkpts3](https://github.com/cinkpts3)

## Project Information

- **Organization**: [The Honeynet Project](https://www.honeynet.org/)
- **Mentors**: Emmanouil Vasilomanolakis, Dario Maddaloni, Artur Cordeiro Urbano
- **Project Size**: Large (350 hours)

## About This Project

IP cameras are frequent targets for cyberattacks due to their widespread use and often weak security.

This project aimed to transform SweetCam into a versatile, multi-protocol honeypot by: 
1. Expanding protocol support for RTSP and ONVIF, enabling deeper interaction with attackers.
2. Introducing template-based device emulation using YAML to simulate real-world cameras (e.g., Dahua, Hikvision).
3. Improving usability with Docker enhancements, automated configuration and a realistic HTTP interface featuring error simulation and multi-language support. 

**Planned Deliverables**: 
- A production-ready SweetCam with RTSP/ONVIF support and 5+ device templates. 
- Optimized Docker deployment (multi-stage builds, Compose profiles). 
- Enhanced HTTP interface (login flows, error simulation, i18n). 
- Comprehensive documentation, including setup guides and protocol specifications. 

**Impact**: This upgrade will equip researchers and defenders with a powerful tool to study attacker behavior, improve IoT security and contribute to the broader honeypot ecosystem.

The work transforms SweetCam from a proof-of-concept into a production-ready honeypot that can simulate multiple IP camera models and capture attacker interactions across different protocols. Itcan be easily deployed by researchers, defenders and educators.

## GSoC Contributions

During the workflow, with the approval of my mentors, some adjustments were made to the original project proposal. As a result, not everything that was initially planned was implemented, while some additional features outside of the original scope were developed instead. These changes allowed the project to adapt to new insights and priorities that emerged during development, ultimately making the outcome more practical and valuable.

### What Has Been Implemented?

#### Template-Based Device Emulation 

- [x] **Device Metadata**: JSON brand configuration for each camera brand
- [x] **Supported Protocols**: Basic RTSP, HTTP, ONVIF, SSH
- [x] **Web Interface Features**: Login, home pages, endpoints exist for each brand
- [x] **CLI Utilities**: Docker Manager, Port Manager, Log Manager

#### Protocol Support
- [x] **RTSP Server**:
  - Basic RTSP methods (DESCRIBE, SETUP, PLAY, PAUSE, TEARDOWN)
  - Basic authentication
  - Session management
  - RTP/RTCP packet simulation with static image loop
  - Brand-specific network recognition
  - Ability to use with VLC
- [x] **ONVIF**:
  - Basic XML/SOAP handling
  - WS-Discovery responder for LAN discovery
  - Session management
- [x] **SSH**:
  - Cowrie integration
  - Authentication

#### Docker Support
- [x] **Multi-stage builds** 
- [x] **Health checks** 
- [x] **Docker Management CLI Tool**:
  - Single camera setup 
  - Multi-instance setup 
  - Custom setup 

#### HTTP Interface Improvements
- [x] **Basic user and admin pages for 6 camera brands** (Hikvision, Dahua, Axis, Mobotix, Reolink, VStarcam)
- [x] **Authentication**: Login and logout functionality with database connection
- [x] **UI designed to match real-world examples**: Home page, settings page, admin page
- [x] **Language support via i18n (EN + ES)**: Internationalisation for language support
- [x] **Dynamic error generation**: Error page for invalid login
- [x] **RTSP/ONVIF management using admin web pages**: UI switch for RTSP/ONVIF

#### Logging
- [x] **Dual Logging Implementation**: JSON + log files and MySQL logging
- [x] **Grafana**: Implementation for log visualisation 
- [x] **Log Manager CLI Tool**: Managing .log files

#### Documentation
- [x] **README.md**: General implementation and usage explanation
- [x] **DATABASE_DOCUMENTATION.md**: Database structure
- [x] **DOCKER_MANAGER_README.md**: Docker management CLI tool
- [x] **LOG_MANAGER_README.md**: Log management CLI tool
- [x] **PORT_MANAGER_README.md**: Port management CLI tool
- [x] **webservices/README.md**: Directory structure + features
- [x] **rtspservices/README.md**: Features and functionality
- [x] **onvifservices/README.md**: Directory structure + features
- [x] **onvifservices/onvif-test-suite/README.md**: Features + usage

#### Testing
- [x] **Unit tests**: Testing individual functions and components in isolation
- [x] **Integration tests**: Testing the interaction between different components
- [x] **Mock tests**: Testing the behavior of the code with mock data
- [x] **Database tests**: Testing the database schema and data operations

## Future Work

### What Has Not Been Implemented?

- [ ] **Forgot password functionality**
- [ ] **Sound support**
- [ ] **Day/night mode**
- [ ] **RTSP video streaming**
- [ ] **RTSP digest authentication**
- [ ] **ONVIF PTZ control**
- [ ] **Brand-specific files in Cowrie**
- [ ] **Fuzzing tests**

## Commit History and Contributions

### Week 1
First week was spent on reading the codebase, understanding the project, and the goals. 

### Week 2
[Updated docker to load two simple sample pages (Hikvision and Dahua).](https://github.com/honeynet/sweetcam/commit/7b14b5fc895a7aed986c72137af497e1e4a16353)

### Week 3
[Brand MOBOTIX was added.](https://github.com/honeynet/sweetcam/commit/e7e0216c45a1e08bb266411fc8f9efba9f45aadc)  
[Brands web pages updated. Ports were updated.](https://github.com/honeynet/sweetcam/commit/7d11bf1ca4ad1a7c24b7bfb83ab227581c3f475a)

### Week 4
[Three new brands were added: Axis, VStarcam and Reolink. Internationalization was added to Hikvision, Axis and VStarcam web pages. Hikvision login page was updated. Dahua home page was updated.](https://github.com/honeynet/sweetcam/commit/50cb6d6971c3d45581124fcea25c246b946ef84a)

### Week 5
[RTSP service development started.](https://github.com/honeynet/sweetcam/commit/00e8e98f842df954ee49cf234d49d2c86d609990)  
[Joystick in vstarcam.pug was made dynamic.](https://github.com/honeynet/sweetcam/commit/359cad39a45be907e5c061b25e9844c671b4d13f)

### Week 6
[RTSP protocol implementation was fixed. Joystick in VStarcam is continuous now.](https://github.com/honeynet/sweetcam/commit/2406aba55116f0527b8fdb622c87278aa93962cf)  
[Minor fixes with database and RTSP.](https://github.com/honeynet/sweetcam/commit/4a87c4f85641792e1b082b16c0c4535f1bb1d812)  
[Minor fixes with DB.](https://github.com/honeynet/sweetcam/commit/fccbe95be271d4ceb25fec2f8bac48b97dfdff04)

### Week 7
[Port manager development started.](https://github.com/honeynet/sweetcam/commit/3dd0da0f07f3ad9121ca3a9eb0a992294853fc4c)  
[Updated documentation.](https://github.com/honeynet/sweetcam/commit/14a8fd2e14f81bca67466933c029426af19fb422)  
[RTSP authorisation.](https://github.com/honeynet/sweetcam/commit/cf447daa17d40e2d7afceb2f193ab0bbc81a4a36)  
[ONVIF service development started.](https://github.com/honeynet/sweetcam/commit/7fa28f768714754e62d486e5b87dccb5cf69be69)

### Week 8
[Brand-specific RTSP and ONVIF responses were added.](https://github.com/honeynet/sweetcam/commit/2a1175491882819f128ece89717fe74806eb304d)  
[Logging issues were fixed.](https://github.com/honeynet/sweetcam/commit/50e8a6f359939c670322a5bc79fef92372ce0836)  
[RTSP management through admin page was added.](https://github.com/honeynet/sweetcam/commit/a8b5e6faef418cd68580da18bdff76a2f66666c4)  
[Minor fixes.](https://github.com/honeynet/sweetcam/commit/3bb0bee0a71f70afb4f42404c665f6766c7a0369)  
[Update README.md.](https://github.com/honeynet/sweetcam/commit/ff91ccaeb858ec8656ef982c242d2055da335008)

### Week 9
[Event logging is implemented. Logger manager is created. Admin authentication web pages are fixed.](https://github.com/honeynet/sweetcam/commit/73d9dc70380d9a8398386371c8fabf82bf6cfbd9)  
[Update README.md.](https://github.com/honeynet/sweetcam/commit/aa6e9b556e2e67d215da3698cdad04e372cb51a7)  
[Log folder.](https://github.com/honeynet/sweetcam/commit/2f96f5d933cc0998fb317fcddf0ea7fca9603451)

### Week 10
[README update.](https://github.com/honeynet/sweetcam/commit/866f343c03199974501741cf8ad121c83bb9587b)  
[DB implementation. ONVIF management from web interface. Changes in event logs.](https://github.com/honeynet/sweetcam/commit/9441af1dda16248fe3d6a56b4b16c5fb66428a36)  
[Cowrie logging was added.](https://github.com/honeynet/sweetcam/commit/7795d8addc415cf23d1bd602993a24fc17923897)  
[Grafana connected to the project.](https://github.com/honeynet/sweetcam/commit/e9cd093fd23ca9a2ec2e9abb82114d7cd9a0968f)  
[Password implementation in Cowrie.](https://github.com/honeynet/sweetcam/commit/4fce1ad6e9c8f80cbc62be9622a29bd8d5289462)  
[ONVIF logging is updated.](https://github.com/honeynet/sweetcam/commit/c21cc6525ba43299c217dc268677ded1120b16d8)

### Week 11
[RTSP and ONVIF UI is improved. Logs fixes. Log manager fixes.](https://github.com/honeynet/sweetcam/commit/d82cd9c19de41504c871e8c7fe5df68bf60e1fc7)  
[Dual event logging is implemented. Fixes in the log manager and the log logic.](https://github.com/honeynet/sweetcam/commit/bb7e8be341d974b22c23fbb835e944b2758fea97)  
[Improved ONVIF and RTSP logging.](https://github.com/honeynet/sweetcam/commit/c128686f183b0227c0e695a3f48fbbfbbc7c4ff6)  
[Minor fixes.](https://github.com/honeynet/sweetcam/commit/ca9484daeeedfde19208ea11931b229695d01aad)  
[New tables are added to Grafana.](https://github.com/honeynet/sweetcam/commit/f042578e6bc4766e229738e67c06b352744a6e83)  
[Payload Grafana tables.](https://github.com/honeynet/sweetcam/commit/fd9786418d8ce6d58941833f50ab58bc67c474db)  
[Docker manager/automated deployment.](https://github.com/honeynet/sweetcam/commit/83781732bb0add79878976cb6bba1a8c9f6935da)

### Week 12
[DB Cowrie fixes. Log manager fixes. Grafana boards update.](https://github.com/honeynet/sweetcam/commit/7e5e77a940dbfdbd8c4fabc21739481140b81ceb)  
[Fixes in Grafana. Web page fixes.](https://github.com/honeynet/sweetcam/commit/887d937d684037263ecc4c31ef47df4cd1d08e4d)  
[Payload logging is implemented.](https://github.com/honeynet/sweetcam/commit/6f20e01ea937927fc526b0238cd70e434af562d3)  
[Documentation update.](https://github.com/honeynet/sweetcam/commit/204a6a8fc26fc170c95eef35e7ce6d02b102af9a)  
[ONVIF logging is updated. ONVIF testing is implemented. Improved inconsistencies.](https://github.com/honeynet/sweetcam/commit/dae3c5e6ef3294d1b021215cc43501c0b54720ab)  
[Tests are written. Logic fixes.](https://github.com/honeynet/sweetcam/commit/c71aa6c7bcd6457db4c2e8d75713f3ec476a6a5e)

### Week 13
[Database fixes. DB documentation. Grafana fixes.](https://github.com/honeynet/sweetcam/commit/7083960d6465943e87be1675505c2eb9956f2963)  
[Fixes.](https://github.com/honeynet/sweetcam/commit/2d3987f17f2a599f75b590bacbc9a50b1fc90cdb)  
[ONVIF fixes.](https://github.com/honeynet/sweetcam/commit/66b15a77df007e0d254dd276c3383b5e3f69ed4f)  
[Unique payload.](https://github.com/honeynet/sweetcam/commit/32dea1cc138db12568afa76bb0bbb83345b4e2cb)

## Challenges and Learnings

During the project, my main challenges were time management and dealing with imposter syndrome. I often worried about not being able to deliver the project on time or meet the expectations of my mentors and the community. Balancing coding tasks with planning and deadlines was sometimes difficult, especially when unexpected issues arose.

Imposter syndrome made me question my abilities, and at times I felt hesitant to ask questions or share my ideas. However, through consistent effort and regular communication with my mentors, I learned to manage my time more effectively, break tasks into manageable pieces, and trust my skills.

This experience taught me the importance of perseverance, asking for help when needed, and maintaining a growth mindset. By the end of the project, I not only improved technically but also gained confidence in contributing meaningfully to open-source projects and collaborating with a wider community.

## Acknowledgements

I would like to thank my mentors Emmanouil Vasilomanolakis, Dario Maddaloni, and Artur Cordeiro Urbano for their support and guidance throughout the project. I express my gratitude to the Honeynet Project and Google Summer of Code for providing me with this opportunity to work on a real-world project and learn from experienced professionals.
