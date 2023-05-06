# A Letter To The Next Capstone Team

## Introduction

Hello and congratulations on reaching your capstone assignment! This project has been an ongoing collaboration effort between the Biology and Software programs at ASU for at least 5 different capstone iterations, and aims to make the process of data collection and query easier and more efficient through each successive iteration. The previous iteration's (22-23) main goal was to reduce the cost of the overall project, and to do that, we had to switch from using AWS as a backend to using Firestore, which is cheaper and offers a far superior developer experience. This switch required the team to rewrite the application from scratch, as the entire client-server architecture and communication strategy had to be redesigned for efficiency, but from now on the sponsor has told us that she wants to stay on the same technology stack so that teams no longer have to work from square one (apparently the previous teams had been doing the same as us beforehand as well). In order to support this change, we have created documentation for the 2 codebases that can be found in the wiki's of the pwa and webUI repositories, as well as the documentation repo (the other repos were mainly for getting commits in for our individual contribution reports). In addition, Ian and myself (Isaiah) have both offered to stay reachable by Dr. Bateman so that we may answer any question you may have, either through text chat and/or calls through slack or other messaging platform. 

With that introduction out of the way, I would like to share some thoughts on possible avenues of improvement that may be made to the project.

## Possible Improvements

### Converting the project from JavaScript to TypeScript

I'm not sure where your experience level is at with web-development, but as of Spring 2023, TypeScript is the leading industry standard with languages, as it's a fast, typesafe superset of JavaScript that yields higher efficiency when collaborating with other devs and can catch many errors that plain JavaScript won't. When I created the projects, I chose JavaScript because we were all more familiar with that than TypeScript, but it's worth the switch, especially when considering the long-term benefits of maintainability that this long-term multiple-team project requires.