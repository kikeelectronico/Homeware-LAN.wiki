This is **important**.
- Follow this steps one by one and in order.
- Be patient
- Use the same Google account in all steps

## Activity Controls

Go to <a href="https://myaccount.google.com/activitycontrols" target="blanck">Activity Control</a> by Google and enable:

- Web & App Activity
- Device Iformation
- Voice & Audio Activity


<kbd>
<img src="https://github.com/kikeelectronico/homeware/raw/master/images/B1C1.png" width="400"/>
</kbd>
<kbd>
<img src="https://github.com/kikeelectronico/homeware/raw/master/images/B1C2.png" width="400"/>  <img src="https://github.com/kikeelectronico/homeware/raw/master/images/B1C3.png" width="400"/>
</kbd>

## Actions on Google Project

Go to <a href="https://console.actions.google.com/" target="blanck">Actions on Google console</a>.

1. Select `New project`.
2. Write a name for the project.

<kbd>
<img src="https://github.com/kikeelectronico/homeware/raw/master/images/B2C2.png"/>
</kbd>

3. Select `Home control`.

<kbd>
<img src="https://github.com/kikeelectronico/homeware/raw/master/images/B2C3.png"/>
</kbd>

4. Select `Smart home`.

<kbd>
<img src="https://github.com/kikeelectronico/homeware/raw/master/images/B2C4.png"/>
</kbd>

5. Go to `Develop` from the top manu and select `Invocation` in the left side menu.

6. Write `Home` as Display Name and click `Save`.

## Enable HomeGraph API

1. Go to <a href="https://console.cloud.google.com/apis/api/homegraph.googleapis.com/overview">Google Cloud Platform</a>, select your project if it is not selected and enable the HomeGraph API.
2. Select `Credentials` under `APIs & Services` from the left side menu.
3. Click `Create Credentials`.
4. Select `API key`.

Take note of the new API key, we will use it later. (Not implemented yet, but write the API key down).

## Configure the project in Actions on Google

1. Go to the <a href="https://console.actions.google.com" target="blanck">Actions console</a> and select the project.

2. Select `Develop` from the top menu and then select `Actions` in the left side menu.

3. Add the fullfillment URL using your domain.

```Markdown
https://<your.domain.com>/smarthome/
```
4. Select `Save`.

5. Go to `Account Linking` in the left side menu.

6. Enter the Client Information that the Homeware assistant gives you and click `Next`:

| Parameter | Value |
| --- | --- |
| Client ID | 123 |
| Client Secret | 456 |
| Authorization URL | https://<your.domain.com>/auth/ |
| Token URL | https://<your.domain.com>/token/ |

7. Enable `Google to transmit clientID and secret via HTTP basic auth header` in Configure your Client and clicking 'Save'.

8. Go to the `Test` section in the top menu.

9. Select `START TESTING`.

## Link your Account

Use your smartphone to link the project. The Home App changes frequently, so it is possible that this steps are not correct.

1. Open Google Home App.

2. Select the `+` button at the top left corner.

3. Select 'Set a device'.

4. Select `Works with Google`.

5. Select the options that looks like:

```Markdown
[test] Home
```

Up & running

Now we should see a light called Bulb in our Google Home App.

Note: If you open the Bulb in the Home App and the Bulb it is not online (there isn't any hardware bulb) the app will say `Not responding` and the `online` will change to false in the database. This is normal, it is part of the API.