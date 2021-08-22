| __Student__            |  [Mohit](https://github.com/mohit038)                      |
|------------------------|-------------------------------------------|
| __Organization__       | [JabRef](https://www.jabref.org/)|
| __Primary repository__ | [JabRef Word Addin](https://github.com/JabRef/JabRef-Word-Addin)
| __Project name__       |  Microsoft Word Integration |
| __Project mentors__    | [Tobias Diez](https://github.com/tobiasdiez), [Christoph](https://github.com/Siedlerchr), [Jonatan Asketrop](https://github.com/k3KAW8Pnf7mkmdSMPHz27)  |
| __Project page__       | [Google Summer of Code 2021 Project Page](https://summerofcode.withgoogle.com/projects/#5782522404798464) |
| __Status__             | Complete                                  |

## Project summary
The primary goal of this project was to create an office addin that would allow JabRef users to insert citations, change citation style, and generate a bibliography without leaving the word document.

## My work during the GSoC period
- Initialized and configured Office Addin project for adhering to best practices (GraphQL, and ESLint/Prettier)
- Features implemented during the GSoC period
  - Insert citation
  - Edit citation
  - Change citation style
  - Create Bibliography
  - Data synchronization

### Insert citation in the document 
- To insert a citation in the document, place the cursor at the location where you want the citation to appear.
- From the list of references under the Library tab, select the reference you want to use.
- As you select the references, the insert citation button will pop up.
- Click on the insert citation button to insert the citation.

![insert citation](https://user-images.githubusercontent.com/62339705/130365263-18ae64ea-45b0-4488-88a7-32f51c3cae5b.gif)

### Edit citation
- To edit a citation, click on the citation you want to edit in the document.
- When you click on a citation, all of the references in that citation will be selected in the library tab.
- Make changes that you want. As you make changes, the save Change button will pop up.
- Click on the save changes button to update the citation.

![Edit citation](https://user-images.githubusercontent.com/62339705/130365003-99f6ff1e-f861-4a3f-aff6-0e6c56e574ec.gif)

### Change citation style
- To change the citation style, select the citation style tab.
- Click on the style you want to use.
- When you change the citation style, all of the citations and bibliography in the document will be updated accordingly.

![change citation style](https://user-images.githubusercontent.com/62339705/130365007-ae1a99b5-ea46-467f-9fd2-0d73578c7e49.gif)


### Create bibliography
- To create bibliographies from all the references in the document, click on the add bib button in the bottom bar

![create bibliography](https://user-images.githubusercontent.com/62339705/130365024-a952bd5f-f0e7-4878-9079-118c92f46bf0.gif)

### Data synchronization
- JabRef addin always keeps your citations and bibliography data in sync with your jabref library. 
  For example, you made some changes in the JabRef desktop app, then whenever you initialize addin in a document, 
  all citations and bibliography in that document are synced with your jabref library.


## What's left to do or can be done?
- JabRef addin currently only supports some of the most common citations. It would be really nice if it supports all of the citation styles.
- A message interface to show error/success/info messages to the users.


## Commits

All of the commits I’ve sent during the GSoC period can be found at:
https://github.com/JabRef/JabRef-Word-Addin/commits?author=mohit038

## Out of the project
  #### [121](https://github.com/JabRef/JabRefOnline/pull/121) Implemented forgot password in jabrefonline
  #### [120](https://github.com/JabRef/JabRefOnline/pull/120) Added Redis to store session Id
  #### [7523](https://github.com/JabRef/jabref/pull/7523) Fixed click behavior
  #### [7547](https://github.com/JabRef/jabref/pull/7547) UI improvements
  #### [7550](https://github.com/JabRef/jabref/issues/7550) UI imporovements


# Conclusion
Overall, working on this project was really fun! I’m pretty happy with the outcome and hoping that the community and the users of JabRef will like it.

I’m really thankful to Google and JabRef for providing me with such a great opportunity which helped me grow quite a bit!. And most importantly, greatly thankful to Tobias Diez, Christoph, and Jonatan Asketrop, who were my mentors throughout the GSoC period. You were the greatest mentors I could’ve asked for!

Since working with the JabRef was great, and now that I’m kind of warmed up working on JabRef addin, my plan is to keep hacking on JabRef addin.


## Statistics

| __Total commits__ |   15  |
|-------------------|-------|
| __Lines added__   | 53900 |
| __Lines removed__ | 39000 |


## Blog posts
[Project blogpost]




[Project blogpost]: https://blog.jabref.org/#july-04-2021-%E2%80%93-jabref-gsoc%E2%80%9921-projects