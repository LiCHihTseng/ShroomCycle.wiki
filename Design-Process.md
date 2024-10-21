## The Problem Space
**Improving Sleep Hygiene in University Students.**<br>
Sleep is considered an essential need for students and from our personal experiences, we were able to see that students in general often take it for granted, staying up late at night and sleeping at odd times due to a variety of reasons. This is why we decided to choose the selected domain as our problem space.

## Target Audience
**Friends who are University Students, who want to improve their sleep hygiene together**<br>
We chose University Students as our Target Audience. This was mentioned to be "Too Broad" by the tutors in their feedback during our design proposal presentation. Thus we decided to narrow down our target audience to Friends who are University Students, who want to improve their sleep hygiene together.
## Themes
Based on data collected from our User Research, we were able to identify certain themes that affected sleep in students.<br>
<p align="center"><img src="https://github.com/user-attachments/assets/aedb1cba-78b9-4ad3-9abb-1ded8887831a" alt="Affinity Diagram" width="700"></p>
Social Media was mentioned by most students since they would spend at least an hour, doom-scrolling on their phones while lying down on their beds.

## Design Considerations
Post generating the themes and affinity diagram, our design considerations for the project were that it should
* Help improve Sleep Quality
* Help Reduce Screen Time before sleeping
* Be Easy to use and Accessible
* Be Collaborative (Social) and Contextual (Mobile)
* Be Affordable

## Ideation
We wanted to make a system that would help users improve their sleep hygiene through accountability.
Our initial idea involved creating a lamp with a set of very bright LED lights. Each Lamp would control a single light in each of the lamps in the friend group and it would turn off only when the user stops using their phone. Considering the ethical issues where people might affect the sleep of others, we decided to change these bright lights to be **subtle and ambient**. This pivot is because we decided that the lamp should act as a reminder, nudging other users that one of their friends has gone to sleep and that they probably should too.<br>
Our idea to ensure that the user has stopped using their phone, was to build a **NFC pad** that would detect the phone as well as wirelessly charge it.
For this prototype, decided to make use of a **pressure sensor** to act as the system that detects whether the user has stopped using their phone since we were unable to implement the NFC detection and wireless charging.<br>
We chose to shape our lamp like a mushroom with the LED lights positioned at the top of the mushroom at the spots and the phone detection pad to be at the bottom. The design can be seen below.<br>
<p align="center"><img width="400" alt="image" src="https://github.com/user-attachments/assets/bc6cbd8b-c344-478a-b42b-5f63ac66aeee"></p><br>
Inspired by how Mushrooms worked in <b>Mario</b>, we chose our lamp to take the shape of a Mushroom since we wanted to help users <i>"Grow"</i> their sleep cycles by using it.




## Storyboard
<p align="center"><img src="https://github.com/user-attachments/assets/6f1aaa49-6b99-4c89-8e8d-d7f91c39b9fd" width="700"></p>

## Alignment with the Design for Location Framework
![diagram](https://github.com/user-attachments/assets/7e862a90-a4b0-40bf-ad2e-f22bfd332251) <br> _http://designforlocation.org/images/diagram.png_<br>

**MOTIVATIONS**<br>
An unobtrusive way to improve sleep hygiene. <br><br>
**PEOPLE**<br>
Friends who are University Students<br><br>
**SITE**<br>
A Bedroom or Sleeping Environment<br><br>
**RESOURCES**<br>
A Mobile Phone<br><br>
**THEME/NARRATIVE**<br>
shroomCycle helps improve sleep hygiene among friends through accountability and nudging.<br><br>
**TRAJECTORY**<br>
* When any user turns off their Bedroom light, it activates the lamp which indicates to other users that someone has slept/might sleep soon.
* User places their phone on the lampstand to turn off their corresponding light and signal other users that they are going to sleep.
* All the users can view who is asleep or awake based on the status of their light.<br><br>
**TOOLS**<br>
* LED Lights
* Pressure Sensor and Bluetooth Sensor
* Arduino <br>
<br>**PUBLIC FACE**<br>
A lamp with the sleep status of each user is shown using LEDs.<br><br>
## Design Iterations

During the creation of ShroomCycle, we went through two major design iterations, refining both the aesthetics and functionality of the product. Each iteration was driven by user feedback and technical considerations, ensuring that the final product would be safe, functional, and visually appealing.

<h4>Initial Prototype: Testing Basic Functionality</h4>
Before finalizing the design, we tested the mushroom concept with users and received mostly positive feedback: out of 42 participants, only 12 expressed dissatisfaction or felt indifferent about the design.

The first design focused on testing the core components of ShroomCycle, particularly the integration of pressure sensors and LEDs. This initial prototype was a proof of concept aimed at determining whether the system could successfully detect when a phone was placed in the lamp and whether the lights could be turned off accordingly. While this prototype achieved basic functionality, it raised concerns about the lamp staying active during the day or when the lights are turned on in the room. Hence a second iteration of the prototype was made with the inclusion of an Ambient Light Sensor that would detect when a user has turned off the lights in their bedroom, which would then turn on the system, signalling other users that one of the users has decided to go to bed.<br>

<p align="center"><img width="400" alt="image" src="https://github.com/LiCHihTseng/ShroomCycle/blob/main/source/Initial_Prototype.png"><br>Prototype with Pressure Sensor and LED lights</p><br>
<p align="center"><img width="400" alt="image" src="https://github.com/LiCHihTseng/ShroomCycle/blob/main/source/Initial_prototype2.png"><br>Prototype with Ambient Light Sensor integrated.</p><br>

<h4>Building the Mushroom</h4>
This phase focused on constructing the physical prototype of the mushroom lamp. The design was crafted to hide all cables neatly within the mushroom's stem, offering both a minimalist aesthetic and a functional solution for cable management. The build incorporated pressure sensors, LEDs, and ambient light sensors, ensuring that the prototype was not only safe but also responsive to user interactions.<br>
<img src="https://github.com/user-attachments/assets/892b0293-3677-4073-a82d-53a9979b5eb8" alt="Building First Prototype" width="400">
<img src="https://github.com/LiCHihTseng/ShroomCycle/blob/main/source/Make_Shroom.png" alt="Initial Prototype" width="400">

<h4>Final Prototype</h4>
<p align="center"><img src="https://github.com/LiCHihTseng/ShroomCycle/blob/main/source/ShroomCycle.png" alt="Final Prototype" width="400"></p>

## User Testing
Once the mushroom prototype was completed, we conducted a more comprehensive user evaluation using a survey to gather feedback. Participants engaged with ShroomCycle and shared their thoughts on its functionality and design. This feedback was crucial for understanding user preferences and refining the product further. More details can be seen on the User Testing Page<br>
<p align="center"><img width="400" alt="image" src="https://github.com/user-attachments/assets/a3c4da0e-be78-40df-b088-755a6c0b2005"><br>User Testing</p><br>

## Work Done by Team Members
<b>Derek</b> - Circuit and Arduino code, Logo Design, Creation of Design Proposal Presentation, Creation of Template for Diary Entry, Interviewer for Autoethnographies, Making of Prototype, Creation of Tradeshow Presentation, Design Process Wiki Page

<b>Danish</b> - Creation of Design Proposal Presentation, Creation of the promotional video, User Tests, Interviewee for Autoethnographies, Making of Prototype, Creation of Tradeshow Presentation, Future Considerations for shroomCycle, Design Process Wiki Page.

<b>Li-Chih Tseng (Jason)</b> - Created the design proposal presentation, collected data from diary entries, Making of Prototype, Interviewee for autoethnographies, Created the survey for user testing, User tests, wrote the README page, and wrote the ethical considerations on the wiki page.

<b>Xinyi Xu</b> - Literature Research on Problem Space, Creation of Design Proposal Presentation, Collecting Data from Diary Entries, Design of Prototype, Making of Prototype, Interviewee for Autoethnographies, User Tests, Creation of Brochure, About Wiki Page, Literature Review Wiki Page.

<b>Yutian Zeng (Yuna)</b> - Collected data from diary entries and did interviews, Created persona, drew the storyboard, Interviewee for Autoethnographies, Made the poster for trade show, wrote the User Research page, and wrote the Trade Show page on Wiki page