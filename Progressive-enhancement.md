Progressive enhancement is a way that a developer can make an application work despite the use of CSS or Javascript. The advantage of this method is that applications can still run and function, even when there is a server error on these files or when people use some kind of older browser that doesn't support the use of such files.

Definition written by me: A progressive enhanced application functions with html code only. The css adds extras to the user experience en the javascript adds even more to this experience. Removing one of this additions doesn't affect the original opperation of the application.

## Examples
### Pinterest
To see how, or if, progressive enhancement is used in existing applications, I did some research on Pinterest. With the Web Developer extension, I disabled javascript, and this is what happened: Immediately after disabling JavaScript, I got the notification that Pinterest is not working without Java. Such a shame...

![pinterest java](https://user-images.githubusercontent.com/118166691/233638287-2cb2ba85-8999-40e5-bd3e-7b6d2c113b34.png)

***
It does work without CSS, despite the structure is horrible...
![pinterest css](https://user-images.githubusercontent.com/118166691/233638529-b54dea3f-37f5-4bc8-b7fa-57798bab5da6.png)

### Marktplaats
Let's take a look at an application that is comparible with my uploading feature for Plant Parents, marktplaats. In this application, the form didn't work anymore after disabling JavaScript. Even the coloring on the button has disappeared (Probably because the buttons are disabled). Again, another bad example...
![marktplaats-java](https://user-images.githubusercontent.com/118166691/233640744-67f82854-6c95-43e1-a8e7-732726fc4ab8.png)

### Amazon
Is there really no application where the form works without javascript?🥺 Aha! Maybe there is! When I disable JavaScript at the Amazon registration page, nothing happens, jeej 🎉

#### Amazon with Javascript
The registration fields give feedback to the user when filled in incorrectly
![amazon-standaard](https://user-images.githubusercontent.com/118166691/233642627-27ded321-7369-4e83-b9be-f7a44b87a0b6.png)

#### Amazon without Javascript
The registration fields don't give feedback on the individual inputs anymore, but it is provided at the top of the form
![amazon-java](https://user-images.githubusercontent.com/118166691/233642806-c49052b6-c1b2-480b-ae4a-9ad8ac5a39c6.png)

#### Amazon without CSS
Even without CSS the form is still visible. The errors are shown above the registration form an all information is provided.🏁
![amazon-css](https://user-images.githubusercontent.com/118166691/233643077-4aee5e28-e6b5-43dd-9618-01a8e84301ad.png)



