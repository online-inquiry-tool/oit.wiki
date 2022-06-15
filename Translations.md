Translation files reside in <https://github.com/online-inquiry-tool/oit/tree/next/src/translations> and anyone with a [Github account](https://github.com/join) can suggest changes to them. If you're not familiar Github and Git, instructions below show how to edit translations files directly in your browser. Instructions assume that you're a collaborator in [the oit repository](https://github.com/online-inquiry-tool/oit). (You may also want to take peek to [Development wiki page](https://github.com/online-inquiry-tool/oit/wiki/Development).)

1. Open [translations](https://github.com/online-inquiry-tool/oit/tree/next/src/translations) folder. There you can choose to add new file(s) by creating one from scratch or by uploading files from your computer. You can edit existing files by first clicking on the file you want to edit and then clicking on the pencil icon (edit file). (In this example we're editing the file `en.yaml`.)
 
   _Create new file or open existing:_

   ![Screenshot_20220614_142041](https://user-images.githubusercontent.com/49225291/173570498-01e4c033-f84e-48c8-8515-000f5a79fa67.png)

   _Edit opened file:_

   ![Screenshot_20220614_142114](https://user-images.githubusercontent.com/49225291/173571408-fb98b27a-2a98-4127-a046-d236d332663d.png)

2. Edit the file. Github's editor has two tabs: _"Edit file"_ and _"Preview changes"_. _"Edit file"_ works more or less like any other notepad program. In _"Preview changes"_ tab highlights your changes to help you keep track of what's changed.

   _"Edit file" tab:_

   ![Screenshot_20220614_142140](https://user-images.githubusercontent.com/49225291/173725977-c4e8102d-e3cc-4097-a696-7e8684f37418.png)

   _"Preview changes" tab:_

   ![Screenshot_20220614_142153](https://user-images.githubusercontent.com/49225291/173726002-2eda357f-a852-4438-98f7-996108b7ae36.png)

3. After you're done editing the file you can commit your changes (think of it as "save to Github"). On the bottom of the editor page you'll find _"Propose changes"_ section. Write a short summary of your change into the first input field (commit summary). You can also add a longer description of your change into the second input field if you want.

   **Please note that the summary field has to be formatted correctly.**

   The format of the summary field is `change_type(scope): summary text`, where:

   - `change_type` is either `fix` if you fix existing translations, or `feat` if you add a new language
   - `(scope)` tells what part of translations you changed. You can use `(lang)` if you changed multiple languages at once or, for example, `(lang en)` or `(lang fi)` if you changed either English or Finnish translations.
   - `summary text` is the actual summary of your change. Please use imperative mood and don't add end punctuation.

   Examples:

   - `fix(lang en): correct capitalization of page title`
   - `feat(lang nl): add dutch translations`
   - `fix(lang fi): change term "teesi" to "väite"`
   - `fix(lang fi): replace few terms with more understandable ones` (you can add a longer description below the summary for details if you want).

   It's not the end of the world if you make a mistake with the summary field. Jari ([`@jarham`](https://github.com/jarham)) can help fixing it.

   After filling in the summary and the optional longer description you can set a new branch name for your change. Github's suggestion for the branch name is also perfectly fine (usually in format `username-patch-n`). If you want to change it to more descriptive one, please use [kebab case format](https://en.wikipedia.org/wiki/Letter_case#Kebab_case) (lower case words, spaces replaced with hyphens, for example `fix-en-page-title`).

   Finally click the _"Propose changes"_ button to commit your change ("save to Github").

   _"Propose changes" section:_

   ![Screenshot_20220614_142351](https://user-images.githubusercontent.com/49225291/173735521-1fd0c5ff-0f4b-4eb6-b6e6-a76288ae6969.png)

4. Open a pull request (think of is as "a request for merging your changes into the software"). A pull request can be used as a place to discuss the change with the team if needed. It will also be automatically built and deployed so you can test your change.

   Pull request's title and optional comment field should be prefilled with text you entered in the previous step and you can just click the _"Create pull request"_ button.

   _"Open a pull request" view:_

   ![Screenshot_20220614_142426](https://user-images.githubusercontent.com/49225291/173750055-93719f7e-fa93-4867-a0b2-bb0a94a3d793.png)

5. Wait for automated build to complete. You should see a note saying "Some checks haven't completed yet". It means that the automated build process is still running. If everything goes well [`@SymcodeBot`](https://github.com/SymcodeBot) should post a comment to your pull request telling about a great success. Bot's comment will also contain a link which will open the app with your changes applied.

   If all is good just wait for an admin or a maintainer to merge your pull request (currently only Jari / [`@jarham`](https://github.com/jarham) can do this). If something goes wrong you can leave a comment in your pull request that it needs fixing. In case of trouble you can mention [`@jarham`](https://github.com/jarham) is your comment and Jari should get a notification (for example: `@jarham: I need some help.`).

   _"Some checks haven't completed yet" note:_

   ![Screenshot_20220614_142511](https://user-images.githubusercontent.com/49225291/173758188-e4da1e01-4df5-4b24-a60a-4bfec6cfe4f4.png)
 
   _`SymcodeBot`'s comment with links to test your changes:_

   ![Screenshot_20220614_142645](https://user-images.githubusercontent.com/49225291/173760619-89e18ab2-9df7-44e5-8ea7-18d8388a0b37.png)

