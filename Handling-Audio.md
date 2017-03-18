# Background
Through preliminary research it looks as though handling the audio will be the biggest challenge. Obviously I chosen to use the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) (WAAPI). This API is much more complex than I anticipated and writing functions to interact with it will be a challenge for me.
# Roadmap for Audio
When considering how to handle audio properly we must take some things into account that will hinder/help users interacting with the app.
## Performance
As a web developer this is always at the top of the list for any project. Because this project is dealing with audio we have to put extra emphasis on performance. Audio and the web go together like peanut-butter and cinderblocks. Aside from the accessibility issues often caused by including audio in a web page/app, there is still no standard format that all browsers handle equally well. MP3 seems to have the most support at this point so we will start with that and see how we do.

Decoding audio over a network is historically a slow process. Every second counts. While doing some research on how to utilize the WAAPI for this project I found a cool project which seems very pertinent to ours.
Jaume Sanchez Elias at [clicktorelease.com](http://www.clicktorelease.com) was experimenting with something similar to what I was thinking. After successfully [parsing a single audio file, and creating 3 separately playable files(!) using javascript and the WAAPI](https://www.clicktorelease.com/blog/loading-sounds-faster-using-html5-web-audio-api.html), he discovered [a faster way to load/play audio using the WAAPI](https://www.clicktorelease.com/tmp/fastload/). If you run the first demo and then the second you will notice how much faster the second method is.
## Processing & Organizing Libraries
Before I ran across [Jaume's experiment](https://github.com/spite/ConcatSoundLoader) I hadn't considered how to handle the libraries for this project. I knew we wanted ability to handle multiple libraries and that these libraries could become heavy and cumbersome to deal with. How we organize these libraries will depend mainly on how complex we want we the app to be. My original thoughts are to organize the libraries like this:

    _libs
      |
      |_sample1
        |
        |_scratch1.mps
        |_scratch2.mps
        |_scratch3.mps
        |
      |_sample2
        |
        |_scratch1.mps
        |_scratch2.mps
        |_scratch3.mps
        |
      |_sample3
        |
        |_scratch1.mps
        |_scratch2.mps
        |_scratch3.mps

As you can you can see, this can get out of hand very quickly as we add samples and libraries. This then leads to these questions:

_**How the hell do we optimize this amount of audio for our app?**_

_**Should we use individual audio files for each scratch and concatenate into a single file at runtime?**_

_**Should we use a single audio file for all the scratch possibilities of a sample and use a method similar to Jaume's to parse the file and chop into individual files?**_

_**Should we use a single audio file for all the scratch possibilities of a sample and come up with a system of marking and tracking individual scratches based on time then find a way to trigger the audio file at the necessary time?**_

That last option probably isn't realistic for a variety of reasons but let's throw everything at the wall and see what sticks.