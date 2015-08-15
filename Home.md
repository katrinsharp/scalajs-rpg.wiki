# scalajs-rpg - scalajs practical guide

Each step has associated git tag, for example step 1 is 'git checkout v10', step 2 - 'git checkout v20'

## Step 1: Cross Project 

The way you should create cross project that is ready for sharing a code between server and client. It is based on <https://github.com/scala-js/scalajs-cross-compile-example>

Play with sbt commands to see it's working:

+ sbt> crossJS/run
+ sbt> crossJVM/run

Note: the code diverges from the example in the link by having 'autoimport' statement as first line of build.sbt and it is needed for IntelliJ to parse the project correctly.

## Step 2: scalajs dom dependency + dom manipulation: very basic html page referencing fast-opt

The way you you can manipulate your dom - it shows you how to import and use your first facade - scalajs-dom. Using scalajs-dom alone it is not a good idea! Please follow through next steps to see how it should be used with conjunction with more facades to make type safer! 

Continuous client side compilation with no optimization:
 
sbt ~fastOptJS (you're going to use it through the rest of tutorial). Note: It picks up the code changes, but the project changes, so if you change dependencies or such, restart it. 

Now you can open index-fastOpt.html from root directory in your web browser and see very ugly page containing the header 'ScalaJS-RPG - fast-optimized version' and statement: 'From shared: 4'. The beauty is that the number 4 comes from the shared code manipulated in Scala, the result is html.

## Step 3: Managing dependencies with sbt-web + the way to insert raw html fragments in the code

The way use 3rd dependencies: js and css. You expect to see 'From shared: 4' jumping to the middle of this page thanks to bootstrap imported and used.

For more info about sbt-web: <https://github.com/sbt/sbt-web>

## Step 4: Converting raw html into type safe html with scalatags + adding basic external css

Same html fragment but this time is type safe with scalatags.

You expect to see 'From shared: 4' is red now due to custom style from external css implied

Word about scalacss: there is a way out there (https://github.com/japgolly/scalacss) to make the actual css class names type safe. Beyond the scope of this tutorial.. for now ..

## Step 5: Creating client end components with scalajs react facade (and local/client backend)

After all, you don't want to reinvent the wheel so you'd want to pick up a js framework that has a scalajs facade for it (maybe you want to write one for framework you like and there is no facade for it, yet ..). Anyways, I picked react because its scalajs facade is awesome!    

You expect to see input + button and see results show up above the input box when you click on the button. TODO component..

For more information about reactjs: <http://facebook.github.io/react>

For more information about scalajs react facade: <https://github.com/japgolly/scalajs-react>

## Step 6: Still local/client backend, but 2 components that update each other

Use scalarx to automatically propagate the changes.

You expect to see 'Suggestions' header under input box. If you type 'wa' as input, you expect to see 2 suggestions show up below the input box.

## Step 7: Adding server to equation. 

How to run things:

+ Run your server in sbt console: sbt>crossJVM/run

+ Run and access your client as before.

Note about server technology: 

We could go with any Scala based server technology. I like Akka-HTTP, so be it.

You expect to see the same but this time todos survive across page reloads. The style is still ugly ..

## Step 8: Nice colors! Also, release js command

You need to switch to crossJS project to be able to run releaseJs command:

    sbt>project crossJS
    sbt>releaseJs

Now you can open index.html (the optimized version) from root directory in your web browser and see nice page.

## Exercises for the reader:

### Packaging server side: 

There is several ways:

<https://github.com/sbt/sbt-native-packager>

<https://github.com/sbt/sbt-onejar>

<https://github.com/sbt/sbt-assembly>

### Packaging client side:

You need to copy everything that index.html is referencing in one place and update index.html to have correct paths.