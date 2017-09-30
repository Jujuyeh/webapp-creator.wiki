# Webapp Creator library


## insertManifest

### Required data:

  - **name**. Package name. Always in lowercase and excluding "com.ubuntu." at the beginning of the name.

  - **desc**. Description of the webapp.

  - **title**. Title or name of the webapp. It will appear in store and in the scope of Apps.

  - **version**. Development version of the webapp.

  - **alias**. Developer alias in lowercase and without spaces.

  - **maint**. Developer or maintainer of the webapp. 

  - **ogra**. Boolean. If true, it will write an Ogra Container "manifest.json" file. If false, it will write the "manifest.json" file of a typical webapp. 

### Current effect:

It edits `/home/phablet/.cache/webapp-creator.jujuyeh/webappCreator/manifest.json`, entering all the parameters mentioned above in their respective fields.

_**IT DOES NOT create** the "manifest.json" **file**. A connection to the command line must be created to **make** both webappCreator directory and "manifest.json" **file**. See **createFiles**._

## insertApparmor
### Required data:

  - **groups** . Trigger table for permissions. Its activation is validated by matching its corresponding table component to character '1' (eg. groups[9] = '1' activates history permissions). They are organized alphabetically:
    - groups[0]. accounts
    - groups[1]. audio
    - groups[2]. calendar
    - groups[3]. camera
    - groups[4]. connectivity
    - groups[5]. contacts
    - groups[6]. content_exchange
    - groups[7]. content_exchange_source
    - groups[8]. debug
    - groups[9]. history
    - groups[10]. in-app-purchases
    - groups[11]. keep-display-on
    - groups[12]. location
    - groups[13]. microphone
    - groups[14]. music_files
    - groups[15]. music_files_read
    - groups[16]. networking
    - groups[17]. picture_files
    - groups[18]. picture_files_read
    - groups[19]. push_notification_client
    - groups[20]. sensors
    - groups[21]. usermetrics
    - groups[22]. video
    - groups[23]. video_files
    - groups[24]. video_files_read
    - groups[25]. webview 

  - **name**. Package name. Always in lowercase and excluding "com.ubuntu." at the beginning of the name.

  - **ogra**. Boolean. If true, it will write an Ogra Container "app.json" file. If false, it will write the "**name**.apparmor" file of a typical webapp. 

### Current effect:

It edits `/home/phablet/.cache/webapp-creator.jujuyeh/webappCreator/**name**.apparmor` or `/home/phablet/.cache/webapp-creator.jujuyeh/webappCreator/app.json`, entering all the parameters mentioned above in their respective fields.

_**IT DOES NOT create** "**name**.apparmor" or "app.son" **files**. A connection to the command line must be created to **make** both webappCreator directory and **the files**. See **createFiles**._

## insertDesktop
### Required data:

  - **name**. Package name. Always in lowercase and excluding "com.ubuntu." at the beginning of the name.

  - **com**. Comment about the webapp. Field for a slogan or a very brief description.

  - **title**. Title or name of the webapp. It will appear in store and in the scope of Apps.

  - **url** . URL of the web to capture in the webapp. It should only contain the domain (and subdomains if applicable) of the web. It MUST NOT contain "http://" or "https://".

  - **arg** . Trigger table for the arguments. Its activation is validated by matching its corresponding table component to character '1' (eg. arg[0] = '1' activates the --fullscreen argument). They follow this order:
    - arg[0]. `--fullscreen`
    - arg[1]. `--accountProvider=PROVIDER`
    - arg[2]. `--accountSwitcher`
    - arg[3]. `--store-session-cookies`
    - arg[4]. `--enable-media-hub-audio`
    - arg[5]. `--user-agent-string=USER_AGENT`
    - arg[6]. `--enable-back-foward`
    - arg[7]. `--enable-addressbar `
    - arg[8]. `--open-external-url-in-overlay`

    Note that `--enable-back-foward` includes `--enable-addressbar`.

  - **subUrl1**, **subUrl2** and **subUrl3**. These are other URLs to which the webapp can access.

  - **urls**. Activation vector for subURLs. Its activation is validated by equating its vector component corresponding to character '1' (eg. urls[1] = '1' activates subUrl2). They follow this order:

    - urls[0]. subUrl1
    - urls[1]. subUrl2
    - urls[2]. subUrl3 

  - **PROVIDER**. Provider for managing Ubuntu ONE accounts. Specified by the user if the `--accountProvider` argument is being used.

  - **USER_AGENT**. Required if you want to specify an alternate User-Agent to the default. It must be specified by the user if the --user-agent-string argument is being used.

  - **https**. Boolean. If true, it will write "https://" instead of "http://" in all specified URLs.

  - **ogra**. Boolean. If true, it will write an Ogra Container "**name**.desktop" file. If false, it will write the "**name**.desktop" file of a typical webapp. 

  - **png**. Boolean. If true, it will set a PNG image as icon. If false, is will set a SVG image.

### Current effect:

It edits `/home/phablet/.cache/webapp-creator.jujuyeh/webappCreator/**name**.desktop`, entering all the parameters mentioned above in their respective fields.

_**IT DOES NOT create** the "**name**.desktop" **file**. A connection to the command line must be created to **make** both webappCreator **directory** and "**name**.desktop" **file**. See **createFiles**._


## insertConfig

### Required data:

  - **name**. Package name. Always in lowercase and excluding "com.ubuntu." at the beginning of the name.

  - **alias**. Developer alias in lowercase and without spaces.

  - **url** . URL of the web to capture in the webapp. It should only contain the domain (and subdomains if applicable) of the web. It MUST NOT contain "http://" or "https://".

  - **subUrl1**, **subUrl2** and **subUrl3**. These are other URLs to which the webapp can access.

  - **urls**. Activation vector for subURLs. Its activation is validated by equating its vector component corresponding to character '1' (eg. urls[1] = '1' activates subUrl2). They follow this order:

    - urls[0]. subUrl1
    - urls[1]. subUrl2
    - urls[2]. subUrl3 

  - **hapticLinks**. Boolean that, if true, enables the "haptic" or "tactile" environments.

  - **USER_AGENT**. Required if you want to specify an alternate User-Agent to the default. It must be specified by the user if the --user-agent-string argument is being used.

  - **https**. Boolean. If true, it will write "https://" instead of "http://" in all specified URLs.

  - **UA**. Boolean. If true, enables the inclusion of a custom USER_AGENT.

  - **audibleLinks**. Boolean. If affirmative enables sounds in links. 

### Current effect:

It edits `/home/phablet/.cache/webapp-creator.jujuyeh/webappCreator/config.js`, entering all the parameters mentioned above in their respective fields.

_**IT DOES NOT create** the "config.js" **file**. A connection to the command line must be created to **make** both webappCreator **directory** and "config.js" **file**. See **createFiles**._

## insertQML

### Required data:

  - **name**. Package name. Always in lowercase and excluding "com.ubuntu." at the beginning of the name.

  - **alias**. Developer alias in lowercase and without spaces.

### Current effect:

It edits all the files contained in the directory `/home/phablet/.cache/webapp-creator.jujuyeh/webappCreator/qml`. All of the above parameters are included only in the "Main.qml" file. The rest of files do not need any special edition at the moment.

_**IT DOES NOT create ANY of the previous files**. You must create a connection with the command line to **make** the required webappCreator **directories** and the corresponding **files**. See **createFiles**._

## createFiles
### Required data:

  - **name**. Package name. Always in lowercase and excluding "com.ubuntu." at the beginning of the name.

  - **ogra**. Boolean. If true, it will create the necessary files for an Ogra Container webapp. If false, it will proceed to write typical webapp files. 

  - **png**. Boolean. If true, it will change the selected PNG icon name to _**name**.png_. If false, it will change the selected SVG icon name to _**name**.svg_.

  - **selIcon**. Boolean. If true, it will proceed to rename the selected icon. If false, it will use a generic SVG icon.

### Current effect:

It creates all the necessary files and folders for the creation of the webapp. They are empty files, except for _Click.wav_ and _.excludes_. They are stored under `/home/phablet/.cache/webapp-creator.jujuyeh/webappCreator/` , so they are temporary files.

## genClick
### Required data:

 _none_

### Current effect:

It generates the package "**name**.**maint**\_**version**\_armhf.click" and stores it under `/home/phablet/.cache/webapp-creator.jujuyeh/webappCreator/`.

## clearTmp

### Required data:

 _none_

### Current effect:

It deletes all files and folders under `/home/phablet/.cache/webapp-creator.jujuyeh/webappCreator/`. 


## lowercase

### Required data:

  - **word**. A char string.

### Current effect:

It returns `true` if **word** contains only lowercase characters.


## interger

### Required data:

  - **word**. A char string.

### Current effect:

It returns `true` if **word** contains only dots and numbers.


## email

### Required data:

  - **word**. A char string.

### Current effect:

It returns `true` if **word** is a valid email.


## URL

### Required data:

  - **word**. A char string.

### Current effect:

It returns `true` if **word** is a valid URL.


## noHttp

### Required data:

  - **word**. A char string.

### Current effect:

It returns `true` if **word** DOES NOT start with "http".


## validName


### Required data:

  - **word**. A char string.

### Current effect:

It returns `true` if **word** is at least two characters long.


## validImage

### Required data:

  - **word**. A char string.

### Current effect:

It returns `true` if **word** it ends with [sS][vV][gG] or [pP][nN][gG].