By default, RagePresence uses generic vehicle pictures for the small manufacturer images. You can add custom pictures by creating a custom Discord Application in the Discord Developer Portal.

## Creating the Application

Go to the [Discord Developer Portal](https://discord.com/developers). If this is the first time that you visit, you might need to agree to some Developer specific Terms of Service.

To create a new App, go to the **Applications** section and click **New Application** on the top right.

![image](https://user-images.githubusercontent.com/11861253/112297110-419f8380-8c74-11eb-9a5f-562eaac26804.png)

On the window that will be opened, enter **Grand Theft Auto V** as the name and click **Create**.

![image](https://user-images.githubusercontent.com/11861253/112297173-52e89000-8c74-11eb-9313-c8a33bde025d.png)

Congratulations! You now have a Discord Application to customize. For this new Discord Application to work with RagePresence, you will need to update the configuration.

## Changing the RagePresence Configuration

By default, RagePresence uses the application created by Lemon. You will need to change it so it uses the new application that you created.

On your Grand Theft Auto V directory, open the file called **RagePresence.json**. In the file, you will find a section like:

```js
    "client_id": "791461792382451752",
```

You need to change the numbers for your custom Application Client ID. This can be found on the **General Information** page of your Discord Application (in this example, is 824231610403913789).

![image](https://user-images.githubusercontent.com/11861253/112297778-0a7da200-8c75-11eb-941c-b6e879538294.png)

Now, replace the Client ID on the configuration file with the new one and save the file. You are now ready to add the required assets.

## Adding the Default Assets

One very important step is to add the default assets for the Map Zones and Vehicle Types. They can be downloaded from the following links:

* [Map Zones](https://drive.google.com/drive/folders/1--jUfOAbavKdwvoMSj9Yb9Tnt4LvfY-2)
* [Vehicle Types](https://drive.google.com/drive/folders/15y7cFSZlW_0gNWVkk3TR5pML3zTcsghA)

Once you have downloaded them, you can add them to your application by going to **Rich Presence**, then **Art Assets** and then clicking on **Add Image(s)**.

![image](https://user-images.githubusercontent.com/11861253/112298399-bfb05a00-8c75-11eb-8614-448a11770e22.png)

You can add more than one image at once, so feel free to add all of them at once.

Once you have all of the default assets uploaded, you can add your custom manufacturer/make images.