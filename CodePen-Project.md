You can work collaboratively by creating a project on CodePen. All the collaborators need a CodePen profile. Creating a profile is easy. Just go to https://codepen.io/ and follow the instructions.

## Creating a project

You only need to create one project for the whole team. This original project will be the place where all the code will be assembled, so who ever creates the project has to manage it. 

You can either create all the project folders and files inside CodePen or import folders and files form your computer.

If you want to import files form your computer, start by creating a project in **VSCode**. You can just do a very basic starter template with all the required files and folders. Note that you can't add images to CodePen, so image folder is not needed (more about this later).

1. Sign in to CodePen

2. Select **Project** form the side menu on the left

**Option 1** - Drag and drop you files from the computer

If you use this option, **do not** drag and drop (or upload) the project root folder into CodePen. Instead, drag and drop (or upload) all the folders and files inside the root folder only. This is because CodePen creates the root folder for you.

**Option 2** - Create the project folders (directories) and files inside the CodePen Project by selecting **New File** or **New Directory**.

You can use my [Example Project](https://codepen.io/NinaW/project/editor/ZBkJzB) as a guide for a starter project.

3. Open you _index.html_ file 

4. Drag down the _PREVIEW_ section to see the code underneath

Your project should look something like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1589811979/codepen_1_l7tyc1.png)

## Sharing a project

Once the project has been created each member of the team can fork it for themselves.

### For project manager:

1. Open **Settings** (top right)

2. Give the project a _title_ and short _description

3. Send everyone a link to the project via email or Slack

4. Click on the **Pin** icon to pin the project to your Dashboard

To access your project in the future, click on your profile pic at the top right corner, select **Dashboard** and then **Projects**.

### For team members:

1. Signs in to your CodePen profile

2. Go to the project page

3. Click on the **+ Follow** link on top left (next to the project name)

4. Select **Fork** at the bottom right corner of the project page

5. Confirm by selecting **Fork Project**

6. Send your project manager a link to the forked project via email or Slack

7. Click on the **Pin** icon to pin the project to your Dashboard

This copies all the project files to your own account. To access your project in the future, click on your profile pic at the top right corner, select **Dashboard** and then **Projects**.

## Linking the project

Once everyone in the team has forked the project, the **project manager** can see each forked project by opening their CodePen profile (click on the profile pic at the top right and choose** Profile**) and selecting **followers**. Other option is to use the links them members have sent.

The team members can see changes in the original project either by using the link to the project or by going to their CodePen profile and  selecting **Following**. This will bring up the project managers CodePen profile where the original project can be found.

## Collaborating on a project

Now that your basic project is set up and everyone has a copy of it, each of you can start working on it independently.

Any changes team members make to their forked projects will not create any changes in the original project. Only the project manager will have control over what goes in.

At this point, you can decide who will work on which part of the project and communicate with each other via Slack. Once a team member thinks her work is done, she can let the project manager know. 

The project manager can then go over the code and copy it to the original project folder.

Once changes are made to the original project, team members can copy them to their own forked projects.

## Images

Unfortunately CodePen doesn't allow you to add images to your project folders. However, you can add links to images that are hosted externally.

Initially, you can use placeholder images to get the project going. All you need to do is add a `src` attribute to your `img` element with a link to placehold.it. You can define the size of the image by adding some numbers representing pixel width and pixel height to the link:

```
<img src="https://placehold.it/400x400" alt="Placeholder Image">
```

### Cloudinary

