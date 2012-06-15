# Build WordCram

...for your own devious purposes.

*Warning!* These directions have been rattled off from memory, so if
something doesn't work, send me a note at wordcram at gmail.

## Requirements

You'll need:

  * git
  * eclipse
  * ant
  * bundler & rake (I'm slowly moving to rake; for now, it just calls out to ant)
  * Processing

## Get the source

`git clone git@github.com:danbernier/WordCram.git wordcram`

## Build WordCram

1. Make a build.properties file in your WordCram directory, with the a
property named `processing.sketchFolder`, set to the path of your
Processing sketch folder.  (It's used in the `publish.local` task,
which builds WordCram and updates your Processing installation, so
you can test out your changes quickly.)

2. `cd` into your WordCram directory, and run `ant`.  This will
create a `build` directory, compile the code, run a few unit tests,
and build a wordcram.jar for you under `build/p5lib/WordCram/library`.

## Something like this:

```
git clone git@github.com:danbernier/WordCram.git wordcram
cd wordcram
echo 'processing.sketchFolder=/path/to/sketchFolder' > build.properties
ant
```

When you're ready to try your new WordCram in a Processing sketch:

```
ant publish.local
```

That should be it!  Let me know at wordcram at gmail if you have any
problems.