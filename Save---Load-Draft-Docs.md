this continues to build on PR https://github.com/3DStreet/3dstreet-editor/pull/202

Documentation for feature to save and load 3dstreet scenes using firebase

questions with answers:
- Q) what is the url format for accessing saved 3dstreet scenes? A) v1 could be [APPDOMAIN]/scenes/[UUID].json and a user can view a scene with a url such as `3dstreet.app/#/scenes/413c75e4-18f7-11ee-be56-0242ac120002.json` where 3dstreet.app loads a 3dstreet json scene path in the URL hash thanks to https://github.com/3DStreet/3dstreet-editor/pull/205.
- Q) How is that served? using cloud function that fetches scenes

- Q) what is the UX / UI for saving a street currently being worked on? A) save only when user presses the button


out of scope:
- Q) what is the UX / UI for a user to share a street for another user to view or remix? out of scope
- Q) how is scene name considered during save process? A) out of scope, scene name doesn't exist yet
- Is there a difference between unnamed street and named street? How does one name a street?
- Q) what is the UX / UI to encourage a new user to remix a street they are currently editing but not saved?
- Q) what is the UX / UI for "remixing" ("save as...") a street currently being worked on? later > save as...

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```