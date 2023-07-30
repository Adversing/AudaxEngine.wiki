Step 3: Create the Main Story
In this example, we have a MainStory class extending the Story class. This class represents the main story of your game and contains the chapters and episodes that constitute the narrative.

java
Copy code
package me.adversing.story;

import me.adversing.engine.story.Story;
import me.adversing.story.chapters.FirstChapter;
import me.adversing.story.characters.MainCharacter;
import me.adversing.story.map.FirstGameMap;

import java.util.List;

public class MainStory extends Story {
    public MainStory() {
        super("storia-principale",
                "Storia Principale",
                "Test",
                List.of(new FirstChapter()),
                List.of(new MainCharacter()),
                new FirstGameMap(),
                false,
                true
        );
    }

    @Override
    public void onStart() {
        getChapterById("chapter-1").onStart();
    }

    @Override
    public void onEnd() {

    }
}