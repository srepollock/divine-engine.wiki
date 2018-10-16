Divine Engine – A Typescript Game Engine

COMP8045 Major Project

Spencer Pollock – A00924319

9-10-2018

Table of Contents

[1. Student Background](#1-student-background)

[1.1. Education](#11-education)

[1.2. Work Experience](#12-work-experience)

[1.3. Volunteering Experience](#13-volunteering-experience)

[1.4. Awards and Highlights](#14-awards-and-highlights)

[2. Project Description](#2-project-description)

[3. Problem Statement and Background](#3-problem-statement-and-background)

[4. Complexity](#4-complexity)

[5. Scope and Depth](#5-scope-and-depth)

[5.1. Message System Requirements](#51-message-system-requirements)

[5.2. Physics System Requirements](#52-physics-system-requirements)

[5.3. Render System Requirements](#53-render-system-requirements)

[5.4. Sound System Requirements](#54-sound-system-requirements)

[5.5. Input System Requirements](#55-input-system-requirements)

[5.6. Entity-Component System Requirements](#56-entity-component-system-requirements)

[5.7. Overall Engine Requirements](#57-overall-engine-requirements)

[6. System/Software Architecture Diagram](#6-system-software-architecture-diagram)

[7. Methodology](#7-methodology)

[7.1. Technologies Used](#71-technologies-used)

[7.1.1. Typescript](#711-typescript)

[7.1.2. NodeJS](#712-nodejs)

[7.1.3. Mocha & Chai](#713-mocha--chai)

[7.1.4. Travis-CI](#714-travis-ci)

[7.1.5. Rollup](#715-rollup)

[7.1.6. WebGL](#716-webgl)

[7.1.7. Instanbul](#717-istanbul)

[7.1.8. Electron](#718-electron)

[7.1.9. Angular](#719-angular)

[7.1.10. Puppeteer](#7110-puppeteer)

[8. Test Plan](#8-test-plan)

[8.1. Writing Engine Unit Tests](#81-writing-engine-unit-tests)

[8.2. Running Engine Tests](#82-running-engine-tests)

[8.3. Continuous Integration](#83-continuous-integration)

[9. Innovation](#9-innovation)

[10. Technical Challenge](#10-technical-challenge)

[11. Development Schedule and Milestone](#11-development-schedule-and-milestones)

[11.1. Stage 1](#111-stage-1)

[11.2. Stage 2](#112-stage-2)

[11.3. Stage 3](#113-stage-3)

[11.4. Stage 4](#114-stage-4)

[11.5. Stage 5](#115-stage-5)

[11.6. Stage 6](#116-stage-6)

[12. Deliverable](#12-deliverables)

[12.1. Deliverable Document Outline](#121-deliverable-document-outline)

[12.2. Stage 1 Example Deliverable](#122-stage-1-example-deliverable)

[13. Conclusion and Expertise Development](#13-conclusion-and-expertise-development)

[14. References](#References)

[15. Changelog](#Changelog)

# 1. Student Background

My name is Spencer Pollock, a fourth term student at the British Columbia Institute of Technology (BCIT) taking the Bachelor of Technology in Computer Systems Game Development. I am currently 21 years of age born and raised in Langley, British Columbia, Canada. Growing up, I have always had a proficiency in understanding computers and technology. I strive to understand how and why things work, and I work towards building tools that can make daily lives easier.

Web development was the first side of the industry that got me hooked on programming, with my first computer course teaching me how to create basic websites and templates in HTML/CSS. Over the next 2 years in high school, I started poking into JavaScript and Flash development, but never anything advanced. Web development has always been the field of technology that has always peaked my interest. Now - with the architecture understanding, system design and other skills learned in the bachelor’s program - I feel is the time to expand into a different side of computing than I am used to and apply transferrable theorem learned.

## 1.1. Education

·       Computer Systems, Diploma, BCIT (September 2014-April 2016)

·       Computer Systems, Bachelor of Technology (BTech), BCIT (September 2016- expected graduation Fall 2018)

## 1.2. Work Experience

·       Chair of the School of Computing and Academic Studies at the BCIT Student Association (SA), Burnaby, BC, CA (June 2017-May 2018)

·       Systems Intern at Sony Imageworks, Vancouver, BC, CA (May 2017-August 2017)

·       Systems Intern at Sony Imageworks, Vancouver, BC, CA (April 2016-August 2016)

## 1.3. Volunteering Experience

·       Program representative, BCIT Big Info, (March 2017)

·       BCIT student representative, BC Tech Summit, (March 2017)

·       Program representative, BCIT Open House, (April 2016)

·       Referee Supervisor, Langley Minor Hockey Association, (September 2012-Present)

## 1.4. Awards and Highlights

·       Lacrosse Nationals, (August 2017)

·       Referee of the Year, Langley Minor Lacrosse Association, (July 2015)

·       Referee of the Year, Langley Minor Hockey Association, (February 2014)

·       Referee of the Year, Langley Minor Lacrosse Association, (July 2013)

·       Referee of the Year, Langley Minor Hockey Association, (February 2012)

# 2. Project Description

The Divine Engine is a Typescript based game engine. Built on latest web technologies and libraries, it allows users to develop and deploy lightweight games in a modern cross-platform development environment. This goal is prioritized to be up and running right out of the box so that all the developer needs to do is add game objects, conditions and the main objective for their games to get off the ground. Developers will also have the option to decide which framework they wish to run and deploy on. By giving the developer the option to choose their own framework the Divine engine is giving them the groundwork to build on and put their ideas into action in an environment they are used to developing with.

The development of the engine will be done in a Test-Driven Staged Delivery methodology. By writing unit tests with expected output, the functions will be designed with a focus in mind. This will mitigate unnecessary functions instead of building a library with unnecessary utility functions to pass data. By using a test-driven-development lifecycle for a project, the testing suite will be built on requirements defined at the top-level design stage and allows for continuous designing and requirement modifications along-side development, while also defining how the software will work instead of “should work.”

The requirements for the engine itself includes an Entity-Component system for game objects, scene managing and switching, a subscription-based messaging system allowing for easy message management by game controllers and game objects themselves, and the ability to define their own game objects and components to be used in the engine allowing for their own unique game features to be added on their own. The developer will be able to add their game objects into the file system and load quickly with the Typescript compiler detecting file changes through its watch feature. The watch feature in the Typescript compiler watches files that - when changed - will trigger recompilation or can be set to run with other plugins and utilities to run additional scripts. This will cut down on debugging time, and mundane tasks of rerunning the engine manually. Utilizing the entity component system, developers can create unique features for their own games in adding their own components (that can be reused in other projects built with the Divine engine by simply adding the files). This will give a valuable resource to the developer: a game that displays updates while they are modifying the game’s code, so they can see how these changes affect the game in real time.

Using some of the latest web-technologies that are mostly community driven projects with constant nightly builds, this project can be updated and released with future-iterations while still compiling to current web standards; which is also a side goal of this project for myself. The engine architecture is set up to run with various frameworks to deploy to multiple systems separately. Lightweight and portable, entity-component game objects that can be user-defined outside of the engine project, usage in modern frameworks that help build to various cross-platform devices, as well as an extensive test suite that is built before development in an aim to fully test the engine are all features described in this proposal.
# 3. Problem Statement and Background

In this age of development - fast-paced, demanding and cut-throat - applications need to be built fast, reliable, and targetable. Things are moving quickly in the industry, and the timeline for developing and creating applications that need to span multiple devices - and work flawlessly mind you - increases daily. Demands are high, and while there are a lot of applications at the fingertips for a developer, none address the issues that regardless of the project, developers want to work in their own environment on their own terms. Developers love to choose how they want to develop and why shouldn’t they? The work they produce on their own terms will be some of their best work, also when being put through a challenge.

That said, with so many different platforms and devices more and more tools are becoming necessary when developing. Adding tools to a project should be made simple, not reading through hundreds of documents and online forums to get things working properly. Using plugins and user-created content in a project is what truly makes it their own. Having more options that you don’t use, than a sliver of small options that you have maxed out is a superior solution.  A variety of large-scale companies are coming to terms with the fact that their creators make just as good if not better work than all the developers at the company combined.

Compounding these problems is JavaScript (JS) itself. JS is the backbone for all modern web development, and with it’s incredible reach and usage on the internet, all modern browser’s JavaScript engines can only run ECMAScript (ES) 5th edition; meanwhile ES 8th (or ES2018) is the latest stable version released. JS has fallen behind, and to pick up some of the slack came TypeScript (TS) by Microsoft, allowing developers to decide which version of ES they wish to. However, while TS can use the latest standards when it does the source code will still needs to be transpiled [❲1❳](#_ftn1) to JS in ES5 for browser compatibility. Just finding this out alone can cause a headache, then configuring the transpiler to transpose the TS code to JS is a nightmare in and of itself. With the steps that follow (porting, debugging, recompiling) there can be multiple phases along the way that fail and need to be addressed.

Continuous-Integration (CI) is a tactic many modern projects are increasingly beginning to use and rely on. This cuts the build time in half as tests can be run and compiled alongside regular compilation, and will kick, scream and yell at the developer if there are issues with the code. Utilizing CI can be a developer’s best friend and will aid the development process by checking your code before you run it, getting a majority of small errors out of the way.

In addition, a developer when developing games must be concerned with reusability in their applications. To build lightweight, 2D based games assets that can be constantly reused and recycled into other projects and applications should be a simple process, but most of the time is spent tailoring them to game-specific information. Building an engine that’s based on being modular for the developer to plug and play their game objects and assets is a feature that major engines don’t address, and the Divine engine does. Following the engines guideline and standards, their own project will take advantage of the engine’s lightweight design and features.
# 4. Complexity

The project described in this document is daunting as I am learning a new language, creating a library, full testing suite, deploying to multiple devices and creating it to be compatible with various frameworks at the same time. Atop that, I am creating my own game engine, that has various components that need to work properly together to excel. There is a lot of moving parts in this engine, and with it come challenges that I have not faced before, more-so on the web development side. When working with a new language just sitting down to read the API can tell oneself volumes about how the developers intended the code to work. Developing in a new language is difficult but remedied by constant work and continuous research on different features it can provide to find the best-suited path to get the functionality required.

Watching user files for changes is a feature naturally integrated into the TS compiler. The engine will need to be set up and begin running for the developer while they are programming and need to begin right after the developer installs the source library. I have yet to see a library use a strategy such as this. When transposing the code and bundling to allow browsers to run the code as JS is difficult to learn and takes time to get working correctly, especially for the latest ES builds. Setting the engine to run the latest builds will be beneficial so that it is not version locked to one syntax that will become obsolete.

The next largest task is to create a messaging system for the engine. How the system is currently depicted in my diagram (Figure 4 and 5), and the engine will be heavily reliant on this messaging system for intercommunication. I will be attempting to use NodeJS streams – my own implementation initially - as the messaging system backbone that will allow simple message parsing for objects to remove messages from the buffer. The usage of streams I have found in a few articles has explained them as difficult to learn and implement for most developers. A fallback method will be to use the EventEmitter stream built into NodeJS and tie it in with the browser emitter class.

Finally, with framework compatibility I’m attempting to create a library that works for both (Electron and Angular applications), so the developer will simply have to choose how they want to deploy the game after they have added the files. It will simplify the build and streamline the development process for games. This project will test the skill acquired from the bachelor’s program at BCIT as it utilizes skills obtained in software engineering, advanced architecture, advanced game programming, game physics, and computer graphics.
# 5. Scope and Depth

## 5.1. Message System Requirements

*R#*

*Description*

*1*

Stream-based messaging system

*2*

All objects can receive messages

*3*

All objects can receive messages of specific types

*4*

Objects do not receive messages they do not specify

*5*

Objects can unsubscribe from messages

*6*

Messages can send information from system to system

The messaging system will be a stream-based messaging system. Streams are a NodeJS construct that allows for easy piping to external functions for quick parsing and specific message handling. In piping messages from the stream, this will give objects the advantage of only receiving messages that they are interested in and never receiving arbitrary messages they don’t need. The messaging system will be used in all systems as the backbone to the engine to pass information around. This will increase performance as well as messages won’t be clogging the system or running on the main UI thread.

## 5.2. Physics System Requirements

*R#*

*Description*

*1*

Rigidbody components with force movement

*2*

Rigidbody object rotation

*3*

2D box collider components with collision detection over the message system

*4*

2D box collision response between game objects over the message system

*5*

Game world gravity effecting objects movement

As the engine is a 2D game engine, the physics system will be based in a 2D world. This system will look at game objects rigidbody, 2D box collider and transform components for information about the game world. Messages will be sent to the physics system when collisions are detected for handling. Objects will be moved with force applied by the physics engine for movement and response.

## 5.3. Render System Requirements

*R#*

*Description*

*1*

Scene loading

*2*

Scene reloading

*3*

Rendering textures

*4*

Rendering sprite sheets

*5*

Rendering sprite animations from sprite sheets

*6*

Allows for layering of textures and UI objects

*7*

UI object selection

The rendering system will display the game to the user on-screen. This will be built using WebGL to load and display images and sprite sheets. With sprite sheets added the system will also be required to render animations on the game objects. Additionally, the rendering system will be required to load textures on different layers to create a depth effect in the game being displayed.

## 5.4. Sound System Requirements

*R#*

*Description*

*1*

Can play game music

*2*

Can play sound effects

*3*

Can play music from game object call

*4*

Can change game music from manager objects

*5*

Can pause music

*6*

Can pause music from manager objects

*7*

Can play tracks on repeat

*8*

Can start music from the beginning at any time

The sound system will be called and utilized through the message system called by game objects and game manager objects. The sound system will be able to play, pause, and stop music or sound effects from running. It will also be able to run sounds on repeat for game music to run continuously. Game objects can additionally call their own sound effects through the message system to run their own effects on conditions hitting, giving the developer quick access to playing sound objects through a sound component in the object.

## 5.5. Input System Requirements

*R#*

*Description*

*1*

Tracks keyboard input

*2*

Messages keyboard input to objects through the message system

*3*

Objects can receive developer specified keyboard input

*4*

UI elements on press or action sends user input messages through the IO system to the message system for handling

*5*

Controller input (Xbox controllers on Windows) handled by the IO system

The input system will use the message system to pass along key’s being pressed by the user, or when on-screen objects receive input. In using the message system game objects can listen for specific inputs defined in the objects and will handle them accordingly. Taking in keyboard input is essential as this will be how the user interacts with the game, and the most important input with this engine is keyboard input and will thus be a focus requirement.

## 5.6. Entity-Component System Requirements

*R#*

*Description*

*1*

Entity-Component game object system

*2*

Developers defined game objects loading from a project (outside of the game engine file system)

*3*

Developer defined components loading from a project (outside of the game engine file system)

*4*

Game managers can access game objects for scene managing

*5*

Unique game object ID’s for easy access

*6*

Game objects can receive messages directly from the message system

*7*

Game objects can send messages directly to the message system

The entity-component system is a key system to this project and will require extensive testing to ensure user objects are read properly by the system and listened to when updated or changed by the TS compiler. The entities will be loaded in both in the engines project folders and the user’s defined project folders. This will allow the developer to add their own entities and components to the project allowing for their own unique game features. The entities will take messages directly form the message system and handle them accordingly by piping them to receive the messages only they are supposed to receive.

## 5.7. Overall Engine Requirements

*R#*

*Description*

*1*

Insert new game objects while the game is running with incremental building

*2*

Restart scene and insert new game objects with incremental building

*3*

Close and re-run application from the initial or specified scene and insert a new game object with the incremental building – specified by the project configuration

*4*

Specified scene loading on startup

*5*

Unit tests for each system in the engine checking each function built into the engine for code debugging

*6*

Continuous integration testing running on source repository checking unit tests for passing to ensure no errors were added in the commit

*7*

Code linting run to ensure code requirements are met and running with tests

*8*

Engine error code system displaying and human readable to pinpoint errors

*9*

Documentation covering 70%> of the code per stage delivered to ensure an API built with development

*10*

Reads an external project file system for developer objects

*11*

Deploy to npm on each push to master as a new version release

*12*

Runnable immediately after installation to a developer’s game project

*13*

Builds an empty project from a console command for developers to get started

*14*

Builds an example project from a console command for developers to see how the engine works

The Divine engine will require extensive testing that will be written before the development of each system to test its functionality and will be required to have unit tests passing before adding to the projects version control. The engine will also be required to have 70% or greater documentation each stage to have a constantly updated documentation during the development process. This will be upheld by Istanbul for code coverage. Upon code review, the project will also deploy to npm after each push to the master branch, for easy publication for developer usage. Another requirement is that the engine will build and run right after installation to projects, for quick new project startup. As well as, building an empty project for developers to start quickly, and an example project for developers to build off of packaged with the engine.
# 6. System/Software Architecture Diagram

Figure 1. The class diagram displayed above shows the classes I will be using in my final project. This is drawn accurate at the time of the initial draft and is subject to changes, but the overall structure will remain the same during development.

Figure 2. The messaging system diagrams displayed above show how the messaging system will work. This is a simple display to state that the messaging system is not complex but accomplishes its task to disperse the messages to the appropriate subscribers.

Figure 3. The architecture diagram is a representation of how the Divine engine will interact with the operating system, and other frameworks to display the game to the users. The Divine engine is a top-level library that when compiled to JavaScript, will be used in either Electron or Angular to display the game. The option is given to the developers as some games can now be built right into a web page running Angular, or as a standalone app on Electron.

Figure 4. The message bus system diagram. This diagram shows how all the systems talk to the message system and interact with the messages. Each message has a message type that will be piped by the message receiver.

Figure 5. The engine update loop diagram. This diagram shows how the engine loop (the process on the right) calls each system’s update (boxes in the middle) that in turn interacts with the message system (process on the right).

Figure 6. The compiler filtration diagram. The Divine engine source code gets transpiled from ESNext (the latest ES) script to ES5 JavaScript to be run in browser or other frameworks.

Figure 7. The Scene State Diagram. The scene management system is the entire diagram depiction. Within the dotted box is the TypeScript watch recompilation loop for scenes. This is how the engine will react when files are changed.

# 7. Methodology

This project will take a modified staged delivery I’m labelling: Test Driven-Staged Delivery.

Figure 8. Test Driven-Staged Delivery.

The Methodology will be as follows:

The development methodology is based on a staged delivery model, combined with test driven development. This tag-team methodology was created to ensure the success of this project while attempting to cut down on debugging time. The process begins the same way as staged delivery; heavy emphasis on software concept (theory and what the program needs), requirement analysis (this proposal) and design of the software itself. These stages are fluid between one another, as at the beginning you switch between them rapidly to create the outline for the project at hand. Once you feel comfortable that the design of the project is complete, you can move into a staged step. A stage is an in-order process, that consists of: writing unit tests; development; running unit tests; debugging; release. Each stage is a single process in the grand scheme of the methodology. While there are multiple “steps” per stage, the completion of the stage is the only way that you can head back to the design stages above. This ensures that you stick to your plan and carry it out. Even when you feel your planning may be flawed just remember that you can always go back to it later.

## 7.1. Technologies Used

## 7.1.1. Typescript

The project will be built entirely in TS and for a TS development. TS is a JS superset, with a major advantage being that it can utilize the latest ECMA scripting standards not yet available to JS. An example of these new standards includes: strongly typed, constants, block-scoped variables and functions, string interpolation and object destructuring to name a few. Along with the scripting advantages, another key advantage of TS is the ability to generate incremental builds natively with the compiler through its watch feature. This allows code compilation on file saving so that developers can test their changes immediately.

## 7.1.2. NodeJS

NodeJS is a JS runtime built on Chromes’ V8 JS engine. The Node Package Manager (NPM) is one of the largest ecosystems of open source libraries available. In deciding a development runtime for the project, Node is a must as the resources built around it are growing daily and maintained regularly as well as its ability to allow quick dependency version control usage. The documentation alone is extensive and constantly reviewed on clarity for developers. Node’s use cases grow every day and I hope to expand on its use cases as well with the Divine engine. NPM will be used as my task runner in the project.

## 7.1.3. Mocha & Chai

Mocha is an asynchronous testing library that displays unit testing clearly and beautifully. The test framework allows for extensive test cases that work in a browser and can be easily plugged into any project. With the addition of Chai, an assertion library usable with any JS testing framework, assertions are meant to be used in a Behaviour-Driven Development or Test-Driven Development style; meaning that its assertions are written in a verbose style giving more clarification to the developer. The purpose in utilizing both of these libraries together is aimed at creating an extensive unit test suite that can be easily created, maintained and reviewable for any developer wishing to add to this project in the future, as well as their own.

## 7.1.4. Travis-CI

With a test-driven development methodology, another utility meant to help speed up the process of testing is Travis-CI. Travis-CI is a continuous integration platform that runs application unit tests when using version control. This aids in development as the unit tests created at each stage will be checked again and followed before the branch changes can be added into the project.

## 7.1.5. Rollup

Rollup is a JS module bundler, compacting libraries to single files for lightweight applications. Using Rollup over Webpack (a more popular bundler tool) boils down to Webpack for applications, Rollup for libraries. Rollup was created to build libraries as efficiently as possible. While this means it falls slightly behind in performance as Webpack packs the code into callable functions, Rollup builds flat dependencies (based on ES6 standards) to evaluate each require statement one by one. With the goal of the project to remain lightweight, Rollup was the final decision for the module bundler.

## 7.1.6. WebGL

WebGL will be the graphics library used in the project as it is one of the most versatile graphics libraries to date. The broad range of browser support will allow the engine to run on all current browsers and give developers a range of targets for their choosing. In using WebGL, a TS wrapper to the JS version of the library will be built to utilize effectively.

## 7.1.7. Istanbul

Istanbul is a testing coverage tracker that checks how well my unit-tests cover my code written. This is useful so that I can ensure all my code is being tested, and that there are no functions or statements missing in my unit-tests as I work.

## 7.1.8. Electron

Electron will be one of the frameworks that developers deploy with. When creating the game in an Electron environment will allow developers to create games that are natively deployable to all the major computer operating systems. As Electron is built off of a Chromium (a fork of Chrome for open-source use), using Puppeteer will allow me to ensure that an Electron application will work and is possible.

## 7.1.9. Angular

Angular will be used in the project to allow the developers to decide for themselves where they would like to deploy the application to. Angular is a widely renowned web application framework that many web developers are familiar with. By giving the developers the chance to develop a game within an Angular application gives them the opportunity to work with a framework they already know.

## 7.1.10. Puppeteer

Puppeteer is a web browser testing framework from Google. Puppeteer can create a headless (no window opens for display) or regular browser for developers to run their scripts and test in. This will allow me to unit-test my engine in a browser, as opposed to running an instance in the command line. This is to ensure that the engine is accessible and running in a browser.
# 8. Test Plan

As previously stated, testing will be a major focus in the development of this engine. Testing occurs at every step, beginning each stage. Test cases are initially written as to give the developer a sense of what expected output shall appear for each function that is written. This is an aspiration to remove potential bugs and unexpected functionality when writing the functions for the first time. As unit tests are created alongside the code being developed, all of the tests will be written per stage. At each stage, all the code will need to pass each test before it will be accepted to the project. This is handled through Travis CI for the project. The unit tests can also be run at any time in the development environment. It will be removed from the released package of the engine.

## 8.1. Writing Engine Unit Tests

When writing unit tests, the developer is to first write what is expected of the function they will code. There shall be various tests that show how the function is expected to work, and a few demonstrating how it should fail. In writing tests that pass on a proper function fail, this ensures that the engine can properly handle incorrect input. Although there will still be print statements telling the developer there is an error, the engine should continue to run in most cases.

At the beginning of development as each system is being created, the unit tests will focus on overall running of the system currently in development. As the project progresses at later dates the unit tests will begin to test class functionality, coherency & performance of the engine. The following snippets of code demonstrate some samples for unit tests that will be written for the engine.

```
import {  
    expect  
}  
from "chai";  
import "mocha";  
import {  
    Engine, EngineArguments  
}  
from "../../src";  
describe("Engine unit testing", () => {  
    let engArgs: EngineArguments = new EngineArguments(0, 0);  
    beforeEach(() => {  
        Engine.start(engArgs, () => Engine.update());  
    });  
    afterEach(() => {  
        Engine.stop();  
    });  
    describe("Engine initialization", () => {  
        it("should have started", () => {  
            expect(Engine.started).to.be.true;  
        });  
        it("should have height set to 0", () => {  
            expect(Engine.height).to.be.equal(0);  
        });  
        it("should have width set to 0", () => {  
            expect(Engine.width).to.be.equal(0);  
        });  
    });  
    describe("Engine start and running", () => {  
        it("should start running when start is called", () => {  
            expect(Engine.started).to.be.true;  
        });  
        it("should be running", () => {  
            expect(Engine.running).to.be.true;  
        });  
        it("should stop when stop is called", () => {  
            Engine.stop();  
            expect(Engine.running).to.be.false;  
            expect(Engine.started).to.be.false;  
        });  
    });  
});  
```
Figure 9. The base engine test suite sample code.

## 8.2. Running Engine Tests

NPM (as my task runner) will be used to run the tests written in order to simplify the process and give users detailed information. The tests are written and kept in a ‘test/’ folder and follow the same filing system as the ‘src/’ folder (or engine source code). The commands for running the unit-tests are configured in NPM’s ‘package.json’ file and use all necessary flags to run the tests. The tests will be conducted at each stage in development to check if the code written follows the use cases defined with no errors. They will also be checked by Istanbul to ensure that all the code being written is also being tested fully. While bugs and issues will get through, the efforts made through testing and defining use cases will not only mitigate them but also allow for help on requirements and expectations of the code being written.

## 8.3. Continuous Integration

As mentioned before, one of the technologies being used in this project is the Travis-CI service to run unit tests when implementing a new feature into the project. As this engine’s final goal is to be packaged and used on npm by other developers, others may feel the wish to contribute and add to the project. As the standards for the project are hard set and defined, having others follow the standards can be a challenge. In order to mitigate this risk having Travis-CI run unit test checks before allowing users to contribute will aid in the maintenance of this project for future development.
# 9. Innovation

Once more, highlighting the innovative nature of this project is to build an engine for developers to build on the latest ECMA scripting standards allowed by TS’s compiler. Being a community-driven project TS is constantly evolving, pushing new technologies to the forefront for developers to access. By giving access to these latest technologies applications can quickly be upgraded to use the next standards that will be pushed out; allowing the Divine engine to be future-proof. By giving the engine the ability to be run future iterations of scripting libraries, this can give developers the options to target their games to specific frameworks and libraries. TS’s compiler supports incremental compilation with a watch flag; this gives developers the advantage of recompiling files when they are changed while the engine is running and being used. This allows fast changes and iterations to code and increased time spent designing instead of debugging. TS also allows for type declarations, unlike JS that is dynamically typed, so developers know exactly what variables are being passed around. Type declaration in strict mode also forces the developer to declare what type the variable is so that there is no guessing by the engine. In using features such as these, the Divine engine is focused to reduce debugging time, especially with its rigorous and comprehensive testing, ensuring quick building and game running. Developers will gain the largest from this engine in removing unnecessary tasks and allowing them to get right down to building their games for game object reusability and fast deployment.

This engine will run on all modern browsers running ES5 JS, as the Rollup package bundler and Babel will ensure transpilation from ESNext TS to ES5 JS as well as module dependency handling that is an issue when converting new ECMA scripts to pre-ES2015 module loaders. When bundling to a single file, the engine can be quickly plugged into frameworks and used in applications with minimal overhead as well as a faster loading time for the application in general. This is critical to the system, as the focus will be to allow the library to run in multiple application run-times. Thus, allowing developers their freedom to pick which framework they wish to use to deploy their application on. When giving this control to the developer, they are now able to use additional libraries to run the engine with. An example of a framework is Electron; built for cross-platform web applications.
# 10. Technical Challenges

With working on this project various challenges arise such as development using the latest ECMA script, applying multiple new plugins and libraries to properly unit test my engine, create API documentation and deploy for usage in various frameworks and usage of the project in various libraries to then be deployed to multiple platforms.

Exploiting ECMA is to push the bounds of web technologies and their usages. Each iteration of the standards gives developers more functionality into what a browser can really do. Learning and understanding how each new feature works and then applying it to an ongoing project at the same time is challenging.

When consuming multiple libraries in a project, dependencies can break over time and will give errors when building the project. The libraries used in this project are very well known, documented and used in projects all over and will give the Divine engine the advantage to target to new standards. Using the various libraries listed previously, the Divine engine will be well tested, documented, and easy to use in various libraries and deployed on multiple platforms.

When combining all these challenges into the scope of this project, I will have to rely heavily on sticking to my methodologies in development to avoid as much risk as possible and to reduce my time debugging with testing. And while testing, errors with building should be consumed by the engine and presented to developers in a human-readable trace manner, again focused on giving the user a modular design of plug and play to each project.
# 11. Development Schedule and Milestones

## 11.1. Stage 1

April 2 – April 23

54 hours

o   Template engine runnable

o   Unit testing framework setup

o   Module packager setup

o   Deployable

o   Debug log to show simulated running

o   Setup test environment/continuous integration testing (Travis-CI)

## 11.2. Stage 2

June 25 – July 2

54 hours

o   Incremental builds setup

o   Linting test scripts

o   Documentation scripts built

o   Library standardization, requirements and guidelines confirmed

o   Error code checking and displaying for the build process

## 11.3. Stage 3

July 16 – September 17

80 hours

o   Messaging system implemented

o   Game objects loading

o   Entity component system built

o   User-defined game objects/components loading

o   Incremental building

o   Scene objects and switching

o   Game managers

## 11.4. Stage 4

September 17 – October 8

80 hours

o   Rendering system built & rendering

o   Camera objects display scene data

o   Sprites renderable

o   Possible input to display scene switching

## 11.5. Stage 5

October 8 – October 29

90 hours

o   Physics system implemented

o   Input system implemented

o   Sound system implemented

## 11.6. Stage 6

October 29 – November 14

54 hours

o   Documentation cleanup

o   Project testing and publishing

o   Sample game project for displaying/sample purposes built

Total hours: 412 hours
# 12. Deliverables

At the end of each stage, a stable version of the engine will be released. While the stable version is not the complete version - as the version tags will reflect while using the semvar method - the deliverable is to show that the code builds, runs, and is comparable with devices that can be developed on top of to reflect the work done at the end of each milestone. The deliverables must pass all tests, and not break any tests prior (as is demanded by CI unless forced to allow for fail otherwise). All code shall be documented, and the documents will be posted online as well at each release. Each milestone works on a portion of the engine in the form of systems. The systems will need to meet the requirements displayed above (in the Scope and Depth section) to be added into the main project. Any additional features or requirements will be handled through project issues.

## 12.1. Deliverable Document Outline

[Release Title]

## Summary

[Describe the major feature/change in the project. Why is it necessary? What makes it so important it has to be added into the project? What does this version do differently?]

## New Features

[Talk of the new features added into this project with this pull request. What has changed since the last version? What is new? How is it different? Perhaps it would be easiest to reference direct commits here?]

## Fixes

[What is it we are now using in the project? How do others use this amazing new feature/change themselves?]

## Resources

[What resources did you use to make this change?]

## 12.2. Stage 1 Example Deliverable

First Version

Summary

A sample engine is up and running, as displayed by the console given output for the user to read. Unit tests check if the engine runs to completion, that the engine will not run without the proper systems setup, checks that it can be closed before the engine, and checks utility functions required by the classes. The engine is compiled to ES2013 script as well as bundled into a single CommonJS readable package to be used in a developer chosen library. Travis-CI was also set up for the projects source control to run when features are pushed to ensure unit tests passing, and all code has been tested before being pushed to the projects main source code.

New Features

·       Base engine running

·       Unit tests building

·       Continuous integration testing run before the code can be merged to the project

·       Code compiling and bundling to a single JS file

Fixes

·       None

Resources

·       Babel config to transpile ES6 to ES3 code - https://github.com/rollup/rollup-plugin-babel#configuring-babel

# 13. Conclusion and Expertise Development

The project defined in this proposal is a project that will become my legacy as a BCIT student, being my final project for my bachelor’s program. It is a culmination of all my skills learned to be finally displayed and also to represent what I can accomplish on my own after 4 years of schooling. This being said, I aim to work hard at this project over the next few months to make it something I am proud to show at companies I apply to, as well as something I hope to continue to build on over the years. There is a growing push in the community that will lead it to the top, and with the added support from Microsoft (now the owner of GitHub), there can only be great things in its future.

This decision to go with TS, something I have only minor experience in before this project, is a stepping stone into my work as a web developer. While something I have always been interested in, have never fully pursued until this time. TS is a language that I believe will become the future standard for web development over JS and will become native in the next few years. Although my expertise in web technologies is non-existent, over the years peering into the web world through the computer screen I have come across various articles claiming to fame the rise of TS. At its core TS it is broken down into JS however, they are almost separate languages as TS has the added benefit of its own unique compiler features and the range of ECMA standards developers can choose from. With this project, I can further explore web technologies and expand my understanding of its use cases on a broader spectrum.

As I have worked on game engines in the past two years, I believe I can bring my expertise gained from the Games Development option bachelor’s at BCIT to the table and make something that developers can use effectively in creating games of their own. Creating games is not an easy task and creating a game engine is all the more complicated, requiring a higher-level knowledge of software architecture to achieve a usable engine where all components mesh together neatly and orderly. In preparing for this project, I have taken time reading the documentation from TS, NodeJS, NPM, Rollup, and the numerous other technologies I will be using in this project so as to effectively create a well put together product. I have also begun and continue to read Game Engine Architecture book by Jason Gregory (Gregory, 2009) to assist in the development of a well-founded game engine for this project.

The research for this project has been a major task, as I hope to play my cards right and develop an extensive game engine that can work and be worked on over the years. I find that it is necessary to develop a strong base structure that can support a multitude of features off-the-bat, that can then be fine-tuned with specifics later on. I have focused heavily on the groundwork, and now I hope to move on to the task itself. In an ever-changing computing environment, the core ideals of this engine will remain the same: cross-platform development and deployment; quick game asset addition and creation; recompilation and quick testing; and a well-tested, core game engine for developers.

In the future, I will continue this project and use it as a method of creating simple games for the masses. I hope to expand on this project and develop it to target mobile platforms (iOS, macOS, Android, Windows, macOS and Linux) as this engine is built on a JS superset and there are multiple frameworks for building multi-platform-based applications. My hopes are that I can grow this engine after its initial completion and release to then build as the backbone to my own game studio. While the daunting task is only beginning, sticking to my projects design, retaining my methodology structure and never straying from my path to complete this project for not just the credits but my own ambitions afterwards will lead to a successful project.
# 14. References

ChaiJS. (2018, 06 25). /Chai Assertion Library/. Retrieved from ChaiJS: http://www.chaijs.com/

Electron. (2018, 06 25). /Electron/. Retrieved from Electron: https://electronjs.org/

Engelschall, R. S. (2017). /New Features: Overview and Comparrison/. Retrieved from ECMAScript 6: http://es6-features.org/

Google. (2018). /Angular/. Retrieved from Angular: https://angular.io/

Gregory, J. (2009). /Game Engine Architecture./ Boca Raton: A K Peters Press.

Istanbul. (2018). Retrieved from Istanbul: https://istanbul.js.org/

Khronos Group. (2018, 06 25). /WebGL Overview/. Retrieved from Khronos Group: https://www.khronos.org/webgl/

Linux Foundation Collaborative Projects. (2018, 06 25). /NodeJS/. Retrieved from NodeJS: https://nodejs.org/en/

Microsoft. (2018, 6 25). /TypeScript/. Retrieved from TypeScript: https://www.typescriptlang.org/

MochaJS. (2018, 06 25). /MochaJS/. Retrieved from MochaJS: https://mochajs.org/

npm, Inc. (2018, 06 25). /npmjs/. Retrieved from npmjs: https://www.npmjs.com/

Preston-Warner, T. (2018). /Semantic Versioning 2.0.0/. Retrieved from Semantic Versioning: https://semver.org/spec/v2.0.0.html

Puppeteer. (n.d.). Retrieved from Puppeteer: https://pptr.dev/

RequireJS. (2017). /CommonJS Notes/. Retrieved from RequireJS: http://requirejs.org/docs/commonjs.html

RollupJS. (2018, 06 25). /RollupJS/. Retrieved from RollupJS: https://rollupjs.org/guide/en

Shaw, R. (2017, 10 19). /TypeScript Package Deployment with Travis CI/. Retrieved from Medium: https://medium.com/@russleyshaw/typescript-package-deployment-with-travisci-df788ffb8563

Syed, B. A. (2018, 06 25). /TypeScript Deep Dive/. Retrieved from GitBook: https://legacy.gitbook.com/book/basarat/typescript/details

Travis CI. (2018, 06 25). /Travis CI/. Retrieved from Travis CI: https://travis-ci.org/

Van de Moere, J. (2017, 02 21). /A 10 minute primer to JavaScript modules, module formats, module loaders and module bundlers/. Retrieved from jvandemo: https://www.jvandemo.com/a-10-minute-primer-to-javascript-modules-module-formats-module-loaders-and-module-bundlers/

Warden, J. (2014, 10 18). /Messaging Systems/. Retrieved from Software Fitness and Gaming: http://jessewarden.com/2014/10/message-systems-in-programming-callbacks-events-pub-sub-promises-and-streams.html

# 15. Changelog

·       2. Project Description: /Detail was added to this section on how this engine will be focused on developers, how new technologies used, and the development methodology described will allow for a well-tested engine to be released at the completion of this project, while also allowing future iterations of the project to be formed./

·       9. Innovation: /Innovation was updated with an updated look at why Typescript is being used in this project, and how it’s allowance for updated scripting standards; compiler options will additionally allow for an increase in productivity and cut on debugging time and process. Asset loading was removed as it is not an innovative feature./

·       5. Scope and Depth: /The Scope and Depth sections was changed to tables described in paragraphs to help describe why the requirements are necessary to the completion of this project./

·       Milestones section: /Merged into the Development Schedule section as each Stage in my project is a Milestone./

·       13.1. Deliverable Example Template: /This section was updated with a sample deliverable outline to demonstrate what deliverable documents will look like for each stage in the development lifespan./

·       9. Innovation: /Removed ‘version control’ as an innovative aspect as it is not./

·       12. 1. Deliverables Template: /Updated the template to what is being used in the project/

·       12. 2. Deliverables Example Template: /Updated the template to match what was described and demonstrate how it will be used./

·       3. Problem Statement: /Rewritten/

·       6. System/Software: /System Architecture Diagram added/

·       7. Methodology: /Description added/

·       7.1.4. Travis CI: /Updated to remove Gulp/

·       11. Development Schedule: /Updated deliverables timeline/

·       13. Conclusion: /Rewritten/

·       7. Test Plan: /Rewritten/

·       7.1 Writing Engine Unit Tests: /Rewritten/

·       3. Complexity: /Rewritten/

·       6. System/Software: /Updated class diagram/

·       6. System/Software: /Added message bus diagram/

·       6. System/Software: /Added engine update loop diagram/

·       6. System/Software: /Compiler filtration diagram/

·       6. System/Software: /Scene managing and TypeScript recompilation diagram/

·       3. Problem Statement: /Added footnote/

·       7.1.7. Istanbul: /Added Istanbul as a technology used./

·       7.1.8. Electron: /Added Electron as a technology used./

·       7.1.9. Angular: /Added Angular as a technology used./

·       7.1.10. Puppeteer: /Added Puppeteer as a technology used./

·       8.2. Running Engine Tests: /Updated the paragraph to NPM from Rollup and included Istanbul./

·       5. Scope and Depth: /Moved this up in order of appearance and changed all headings accordingly (also changed here accordingly)./

·       11. Development Schedule: /Updated development schedule to reflect properly./

·       12.2. Stage 1 Example: /Removed version and date from the example deliverable./

---

[❲1❳](#_ftnref1) *Transpile*: a source-to-source compiler, transcompiler or transpiler is a type of compiler that takes source code written in a language (example: TypeScript) as input and outputs the equivalent code in another language (example: JavaScript).