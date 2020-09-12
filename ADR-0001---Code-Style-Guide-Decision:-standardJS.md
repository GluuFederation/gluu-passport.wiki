# ADR-0001 - Code Style Guide Decision

* Status: accepted
* Deciders: Chris, Kiran
* Date: 2020-09-12

## Context and Problem Statement
So far we had no Style Guide to follow, as passport became an important project and should be open to contributors, defining a style guide to be followed by contributors became crucial for a more effective collaboration.

Discussed briefly in issue [#109](https://github.com/GluuFederation/gluu-passport/issues/109)

## Decision Drivers <!-- optional -->

* Different coding style going through files, according to whom developed.
## Considered Options

* [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)
* [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
* [standardJS Style Guide](https://standardjs.com)

## Decision Outcome

Chosen option: **standardJS**, because it have a better [ecosystem](https://standardjs.com/awesome.html), licensed under **Creative Commons**.
This text extracted from standardJS readme says a lot:

_This module saves you (and others!) time in three ways:_

_No configuration. The easiest way to enforce consistent style in your project. Just drop it in._
_Automatically format code. Just run standard --fix and say goodbye to messy or inconsistent code._
_Catch style issues & programmer errors early. Save precious code review time by eliminating back-and-forth between reviewer & contributor._
_Adopting standard style means ranking the importance of code clarity and community conventions higher than personal style. This might not make sense for 100% of projects and development cultures, however open source can be a hostile place for newbies. Setting up clear, automated contributor expectations makes a project healthier._

_For more info, see the conference talk "Write Perfect Code with Standard and ESLint". In this talk, you'll learn about linting, when to use standard versus eslint, and how prettier compares to standard._

