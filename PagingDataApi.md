# What is Paging?
If you are already into Android Development, then I am pretty sure that you know about RecyclerView.

# Why do we use RecyclerView? 

We use it to display list of data. And this list in some cases can be huge, in-fact so huge. Consider any OTT application, you see a list of movies or media files; and this list may contain thousands of items.

Will you fetch all these thousands of items at once and create view objects to display all items at once? Of course a BIG NO.

It is a very bad idea to fetch this many items at once and create view components for it. It will requires too much network bandwidth (if data is coming remotely) and it will also use too much system resources to display that huge data set at once.

So an efficient solution is divide your large data set into small pages, and fetch them page by page.

Jetpack released Paging Library long back, and I have already published a complete guide about Android Paging Library here.

But now we have Paging 3.0. And it is really really better than the previous version. And the best part is Kotlin Coroutines, Flows or RxJava is officially supported now.

In this tutorial I will teach you, how you can create a paged list using paging 3.0 with your backend api.


# Backend API
In most cases we fetch data from a Backend API. And for this tutorial I’ve selected this free JSON API. 
https://api.instantwebtools.net/v1/passenger?page=0&size=10
 
Here you can see in the API we are passing page index and page size. It is a dummy API and you can use it as well.

# **Creating a new Project**
Now, let’s start a new project to implement Jetpack Paging 3.0.

I have created a new project using an Empty Activity, and with Kotlin Language.

Come inside project level **build.gradle**  and add the following **classpath**
  `classpath "androidx.navigation:navigation-safe-args-gradle-plugin:2.3.0"`
 
Now come inside app level **build.gradle** file and add these two plugins. 
`apply plugin: 'kotlin-kapt'`
`apply plugin: "androidx.navigation.safeargs"`
 
**# add these dependencies and sync the project.**

    //Kotlin Coroutines
    implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:1.3.9"
    implementation "org.jetbrains.kotlinx:kotlinx-coroutines-core:1.3.9"
 
    // ViewModel and LiveData
    implementation "androidx.lifecycle:lifecycle-extensions:2.2.0"
 
    //New Material Design
    implementation 'com.google.android.material:material:1.3.0-alpha02'
 
    //Android Navigation Architecture
    implementation "androidx.navigation:navigation-fragment-ktx:2.3.0"
    implementation "androidx.navigation:navigation-ui-ktx:2.3.0"
 
    //OKHttp Interceptor
    implementation "com.squareup.okhttp3:logging-interceptor:4.9.0"
 
    // Android Jetpack Paging 3.0
    implementation "androidx.paging:paging-runtime:3.0.0-alpha06"
 
    //Glide to load images from URL
    implementation 'com.github.bumptech.glide:glide:4.11.0'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.11.0'
 