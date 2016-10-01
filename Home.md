OnlyFives

This project is intended to help filter users ratings and solicit feedback. 

Use Case:

As a developer I want only 4 and 5 star ratings to be taken to the Play Store to review my application. 
With Only Fives you can filter who intends on rating 4 or 5 stars and make decisions like solicit feedback or take them to the Store. 


An .aar file of the latest build is included to make things simple. 

To include into your project add the following to your apps build.gradle
Be sure to also add the .aar to your libs folder

    allprojects {
       repositories {
          jcenter()
          flatDir {
            dirs 'libs'
          }
       }
    }

    dependencies {
        compile(name:'onlyfives', ext:'aar')
    }