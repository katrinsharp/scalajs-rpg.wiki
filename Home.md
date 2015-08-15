# scalajs-rpg - scalajs practical guide

Each step has associated git tag, for example step 1 is 'git checkout v10'

## Step 1: Cross Project 

The way you should create cross project that is ready for sharing a code between server and client. It is based on https://github.com/scala-js/scalajs-cross-compile-example

Note: the code diverges from the example in the link by having 'autoimport' statement as first line of build.sbt and it is needed for IntelliJ to parse the project correctly.

## Step 2: scalajs dom dependency + dom manipulation

The way you you can manipulate your dom - it shows you how to import and use your first facade - scalajs-dom. Using scalajs-dom alone it is not a good idea! Please follow through next steps to see how it should be used with conjunction with more facades to make type safer!   


