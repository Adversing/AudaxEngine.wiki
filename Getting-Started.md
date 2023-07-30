1. Getting Started <a name="getting-started"></a>
Audax Engine provides a simple API for building interactive text-based stories and games. To get started, follow these steps:

Include the necessary libraries and packages.
Create an instance of the AudaxEngine class.
Define your main story and its starting point.
Run the game by calling the onStart method of the main story.
Here's a step-by-step guide to getting started:

Step 1: Include Libraries
Make sure you have the necessary libraries and packages imported in your project. For this example, the required packages are:


package me.adversing;

import me.adversing.engine.core.AudaxEngine;
import me.adversing.engine.core.handlers.StoryHandler;
import me.adversing.story.MainStory;