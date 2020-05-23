You can work on a project collaboratively by creating a CodePen Project. All the collaborators need their own CodePen profiles for this to work.

## Creating a profile

Creating a CodePen profile is easy. Just go to https://codepen.io/ and follow the instructions.

## Creating a project

You only need to create **one project** for the whole team. This original project is where all the code will be assembled, so who ever creates the project has to manage it. 

You can either create all the project folders and files inside CodePen or import folders and files form your computer.

If you want to import files form your computer, start by creating a project in **VSCode**. You can just do a very basic starter template with all the required files and folders. Note that you can't add images to CodePen, so image folder is not needed (more about this later).

1. Sign in to CodePen

2. Select **Project** form the side menu on the left

**Option 1** - Drag and drop you files from the computer

If you use this option, **do not** drag and drop (or upload) the project root folder into CodePen. Instead, drag and drop (or upload) all the folders and files inside the root folder only. This is because CodePen creates the root folder for you.

**Option 2** - Create the project folders (directories) and files inside the CodePen Project by selecting **New File** or **New Directory**.

You can use my [Example Project](https://codepen.io/NinaW/project/editor/ZBkJzB) as a guide for a starter project.

3. Open you _index.html_ file 

4. Drag down the _Preview_ panel to see the code underneath

Your project should look something like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1589811979/codepen_1_l7tyc1.png)

Check [Project Editor](https://blog.codepen.io/documentation/project-editor/) and [Directories and Files](https://blog.codepen.io/documentation/directories-and-files/) for more information.

The CodePen Projects are different than Pens. For Pens, you only add the HTML inside the `body` tag. For Projects you have to addd all the HTML as you would in your VS Code. So you need to add a `doctype` declaration as well as `head`, `html` and `body` tags.


## Sharing a project

Once the project has been created each member of the team can fork it for themselves.

### For project manager:

1. Open **Settings** (top right)

2. Give the project a _title_ and short _description_

3. Send everyone a link to the project via email or Slack

4. Click on the **Pin** icon to add the project to your Dashboard

### For team members:

1. Sign in to CodePen 

2. Go to the project page via the link you have been sent

3. Click on the **+ Follow** link on top left (next to the project name)

4. Select **Fork** at the bottom right corner of the project page

5. Confirm by selecting **Fork Project**

This copies all the project files to your own account as if it was your own project.

6. Send your project manager a link to the forked project via email or Slack

7. Click on the **Pin** icon to add the project to your Dashboard

## Accessing the project 

To access the project you copied (or created if you are the project manager), click on your profile pic at the top right corner, select **Dashboard** and then **Projects**.

## Linking the project

Now that everyone in the team has forked the project, the **project manager** can see each forked project by opening her CodePen profile (click on the profile pic at the top right and choose **Profile**) and selecting **followers**. Other option is to use the links team members have sent.

A team member can see changes in the original project either by using the link to the project or by going to her CodePen profile and selecting **Following**. This will bring up the project managers CodePen profile where the original project can be found.

## Collaborating on a project

After these steps everyone has a copy of the project and each one of you can start working on it independently. Always [remember to save](https://blog.codepen.io/documentation/saving-running-project/) any changes you have made by clicking on the **Save** button on top.

Any changes team members make to their forked projects will not create any changes in the original project. Only the project manager will have control over what goes in.

At this point, you can decide who will work on which part of the project and communicate with each other via Slack.

When a team member is ready to submit her work, she can let the project manager know. The project manager can then go over the code and copy it to the original project.

Once changes are made to the original project, team members can copy them to their own forked projects.

## CodePen Views

When you want to see how the project looks like in the browser or when you want to use Chrome Dev Tools to view it on different screens, click on **Change View** button on top and select **Debug Mode**. 

This will show you a 'live' version of the project in another browser tab and you can open Dev Tools form there.

Check [Debug View](https://blog.codepen.io/documentation/debug-view/) for more information.

## Images

Unfortunately CodePen doesn't allow you to add images to your project folders unless you are a pro member. However, you can add links to images that are hosted externally.

Initially, you can use placeholder images to get the project going. All you need to do is add a `src` attribute to your `img` element with a link to [placeholder.com](https://placeholder.com). You can define the size of the image by adding some numbers representing pixel width and pixel height to the link:

```
<img src="https://placeholder.com/400x400" alt="Placeholder Image">
```

### Cloudinary

[Image optimisation](https://medium.com/earthbased-media-co/how-to-optimize-images-for-web-without-losing-quality-7d0b067d894f) is a very important part of front-end web development. One reason CodePen doesn't allow images/videos is that hosting them can take a lot of space.

There are free image/video hosting services called **content delivery networks** (CDN for short) available though. One I use is [Cloudinary](https://cloudinary.com/). You can create an account and download all your images/videos to their server. Then you can link the images form there to your CodePen project.

1. Create an account at https://cloudinary.com

2. Watch the [Dashboard Intro](https://res.cloudinary.com/orlyborly/video/upload/Training/UI_Final-2.mp4) video

3. Watch the [Media Library Intro](https://res.cloudinary.com/orlyborly/video/upload/Training/Media_Library_Final.mp4) video

4. Watch the [Transformation Basic](https://res.cloudinary.com/orlyborly/video/upload/Training/transformations_UI_final.mp4) video

5. Watch the [Media Library Upload](https://res.cloudinary.com/orlyborly/video/upload/Training/Upload_ML_Final.mp4) video

6. Watch the [Optimization Tips](https://res.cloudinary.com/orlyborly/video/upload/Training/optimizations3.mp4) video


