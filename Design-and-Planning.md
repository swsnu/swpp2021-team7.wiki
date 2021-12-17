# **Design and Planning**

## **Document Revision History**

*  Rev. 1.0 2021-10-30 - initial version
*  Rev. 1.1 2021-11-13
*  Rev. 1.2 2021-12-11
*  Rev. 1.3 2021-12-14
*  Rev. 2.0 2021-12-17 

## **Member**

Eunbin Kang, Sohyun Kim, Jiho Park, Youngchae Yoon

---

## **System Architecture** <br />

### **Model** <br />

Entity-Relationship diagram (E-R Diagram) of out model design is as follows:

<img src="https://user-images.githubusercontent.com/35527037/139521871-30cfa028-2182-46d4-ae10-332c69771269.png" width="1024">

Each square means Entity and Entities are connected by a line, which means Relationship. This means that when a line enters an entity in multiple branches, several entities may correspond.

### **View** <br />

User interface for our view design is as follows:
![swpp wireframe (2)](https://user-images.githubusercontent.com/35980235/139518374-84222e1c-cb50-41a2-b6a3-0868c5fd650d.jpg)


The functionality and requirement for each page are as follows:

#### 1. Login

1-1. Signin Page ('/sign/login')

| Field name  | Type |
| ------------- | ------------- |
| signin-email-input  | email (regex) |
| signin-password-input  | password (string)  |
| signin-submit-button  | Button (form submit)  |
| signin-account-create-button  | Button |
| signin-find-account-button  | Button |

- User can log in the VIDOL service
- User can type email in `signin-email-input`
- User can type password in `signin-password-input`
- User can submit the form by click `signin-submit-button`
- If user's account information is wrong, remain on the `signin page` and show the error message to the user.
- If user wanted to create new account, click `signin-account-create-button` and redirect to `signup page`.
- If user forgot owned account, click `signin-find-account-button` and redirect to `find account page`.

1-2. Signup Page ('/sign/join')

| Field name  | Type |
| ------------- | ------------- |
| signup-email-input  | email (regex) |
| signup-surname-input  | name (regex) |
| signup-given-name-input  | name (regex) |
| signup-password-input  | password (string, regex)  |
| signup-re-password-input  | password (string, regex)  |
| signup-submit-button  | Button (form submit)  |
| signup-login-button  | Button |
| signup-find-account-button  | Button |

- User can create an account by his/her information
- User can type email in `signup-email-input`
- User can type password in `signup-password-input` and `signup-re-password-input`
- A value of `signup-password-input` and `signup-re-password-input`'s must be same.
- User can type his/her name in `signup-surname-input` and `signup-given-name-input`
- If user forgot owned account, click `signup-find-account-button` and redirect to `find account page`.
- If user have had an account already, click `signup-login-button` and redirect to `signin page`.
- After user click `signup-submit-button`, the form must check the validation of values of inputs.
- If the value of  `signup-email-input` is conflict with exist accounts list from database, remain on the `signup page` and show the error message to user.
- If there is no problem in all fields, create the account by the values in the form and redirect to `signin page`.


#### **2. Search & Ranking**

2-1. Main Page ('/')

| Field name             | Type   |
| ---------------------- | ------ |
| go-rank-button         | Button |
| search-input           | Input  |
| search-button          | Button |

- User can check the top 10 idol search rankings in `HotRankingList`
- User can click one of the idol in the `HotRankingList`. When user clicks one of the idol in the `HotRankingList`, user is redirected to `Search Result Page('/search/member/:id' or '/search/group/:id')`
- User can click `go-rank-button` button. When user clicks `go-rank-button` button, user is redirected to `Ranking Page('/rank')`
- User can type idol search keyword in `search-input` input and click `search-button` button
- After searching, the user can check the search result list
- User can click one of the search result lists. When user clicks one one of the search result list, user is redirected to `Search Result Page('/search/member/:id' or '/search/group/:id')`

2-2. Search Result Page ('/search/:id' or '/search/group/:id')

| Field name             | Type   |
| ---------------------- | ------ |
| idol-like              | Button |
| scrap                  | Button |
| comment-input          | Input  |
| comment-create         | Button |
| comment-edit           | Button |
| comment-delete         | Button |
| go-video-indexing      | Button |

- User can see crawled information from the Internet, SNS, Youtube, and shared an indexed video
- User can click `idol-like` button
- After clicking `idol-like` button, the current idol member or group is saved in My Page
- User can click `scrap` button
- After clicking `scrap` button, the corresponding article address is saved in My Page
- User can see comments for the corresponding idol
- If the user types content in `comment-input` input and clicks the `comment-create` button, a new comment written by the user is posted to the current page
- If the user already wrote a comment, the user can click `comment-edit` button
- After clicking `comment-edit` button, the corresponding comment becomes editable and the user can change comment content.
- After changing comment content, the user can click `comment-edit` button and the corresponding comment becomes uneditable
- If the user already wrote a comment, the user can click `comment-delete` button
- After clicking `comment-delete` button, delete-comment-confirm pops up
- After clicking "confirm" in delete-comment-confirm, the corresponding comment is deleted
- User can click `go-video-indexing` button. When user clicks `go-video-indexing` button, user is redirected to `Video Indexing Page('/video')`

2-3. Ranking Page ('/rank')
- Users can check all the idol search rankings
- User can click one of the idols on the page. When user clicks one of the idol, user is redirected to `Search Result Page('/search/member/:id' or '/search/group/:id')`

#### 3. **Video Indexing**

3-1. Entry Page ('/video')

| Field name                   | Type                       |
| ---------------------------- | -------------------------- |
| Video link                   | YouTube video link (regex) |
| Cut Scenes Button            | Button                     |
| Extract my idol parts button | Button                     |

- User can type the link of the video to get indexed.
- If typing nothing or links with the wrong format, the buttons are disabled.
- User can move to /video/result by clicking Cut Scenes Button.
- User can move to /video/search by clicking the `Extract my idol parts` button.
- Server starts to get the video from the link and index it.
- If the link is invalid, which means that the format is appropriate but the video is deleted or is private, an alert appears and the page does not change.

3-2. Search Idol Page ('/video/search/')

| Field name             | Type   |
| ---------------------- | ------ |
| Search input           | text   |
| Search button          | Button |
| Search result button   | Button |
| Request support button | Button |

- User can type the name of the idol trying to get parts of it.
- If the user types nothing, the search button is disabled.
- If the user clicks the search button with input, the search result appears under the input box.
- Buttons of idols that we have pre-trained model are activated.
- Buttons of idols with no pre-trained model are disabled.
- When a user clicks the idol button activated, the user gets redirected to /video/result.
- Next to idol buttons which are disabled, there is a 'Request support' button.
- When clicking the 'Request support' button, the request gets sent to the server.
- 'Request support' button gets disabled when once clicked.

3-3. Scene Cut Page ('/video/result')

| Field name                  | Type   |
| --------------------------- | ------ |
| Save Selected Scenes Button | Button |
| Scene                       | Button |

- Users can see the timeline of the video indexed with scene changes.
- Users can click each scene to include or exclude it in the final video.
- When clicking not selected scene, it gets colored.
- When clicking an already selected scene, its background gets removed.
- If no scene is selected, the Save Selected Scenes button is disabled.
- When clicking the Save Selected Scenes button, the video with selected scenes gets downloaded. Users can stay on the page and keep editing.

3-4. Extracting Selected Idol Page ('/video/result')

| Field name                  | Type   |
| --------------------------- | ------ |
| Save Selected Scenes Button | Button |
| Share Timelines Button      | Button |
| Scene                       | Button |

- Users can see the timeline of the video indexed with the selected idol.
- Users can click each scene to include or exclude it in the final video.
- When clicking not selected scene, it gets colored.
- When clicking an already selected scene, its background gets removed.
- If no scene is selected, the Save Selected Scenes button is disabled.
- When clicking the Save Selected Scenes button, the video with selected scenes gets downloaded. Users can stay on the page and keep editing.
- When clicking the Share Timelines button, the server saves the timeline and matches it to the selected idol.
- When sharing process is done, confirm button suggests moving to the search result page of the idol to check the shared timelines appears.

#### **4. My Page**

4-1. My Page('mypage/:id')

| Field name     | Type   |
| -------------- | ------ |
| cancel-like    | Button |
| delete-article | Button |

- Users can check my activities in `My Page('/mypage/:id')`
- Users can see their favorite idols list in `List of my idols`
- When user clicks one of the idol in `List of my idols`, user is redirected to `Search Result Page('/search/member/:id or '/search/group/:id'')`
- When a user clicks `cancel-like` button next to the idol's name, that idol is removed from `List of my idols`, and the user redirects to the updated page.
- Users can see their scraped articles list in `Scraped articles`
- When a user clicks one of the articles in `Scraped articles`, the user is redirected to the original page of the article.
- When a user clicks `delete-article` button next to the article, that article is removed from `Scraped articles`, and the user redirects to the updated page
- Users can see their comments in `My Comments`
- When user clicks comment's content, user is redirected to `Search Result Page('/search/member/:id' or '/search/group/:id')`

### **Controller** <br />
![Controller](https://user-images.githubusercontent.com/20149216/146499449-c581c0d3-6b40-49e6-9c42-582003a07f0f.jpg)

## **Design Details** <br />

### **Frontend Components** <br />

Tables below are the frontend components. The attributes and the methods of each component are listed in each box.
![Frontend Component](https://user-images.githubusercontent.com/20149216/146502552-f51f4fa2-2b5f-4468-80de-1b4b12fc6d89.jpg)

### **Frontend Algorithms** <br />
Algorithms required for implementation are written below, based on their component.
1. Main
- `handleSubmit`: Call backend API(GET /api/search-result/search/:keyword)
- `onClickGoVideoIndexingButton`: Ridirect to `Video Indexing Page ('/video')`
2. HotRankingList
- `handleClick`: Redirect to `Ranking Page ('/rank')`
3. RankItem
- `onClickName`: Redirect to `Search Result Page ('/search/:id' or '/search/group/:id')`
4. SearchResult
- `onClickIdolLikeButton` : Call backend API(GET api/search-result/:isGroup/:instance_id)
5. CommentList
- `onClickCreateCommentButton`: Call backend API(POST api/search-result/comment/:isGroup/:instance_id) with comment content.
6. Comment
- `onClickEditButton`: If comment is not editable, make comment editable. If comment is editable, call backend API(PUT /api/comment/:comment_id/member/:member_id or PUT /api/comment/:comment_id/group/:group_id)
- `onClickDeleteButton`: Pops up delete-comment-confirm and if user clicks "confirm", call backend API(DELETE /api/comment/:comment_id/member/:member_id or DELETE /api/comment/:comment_id/group/:group_id)
7. CrawledLinkItem
- `onClickScrapButton` : Call backend API(POST /:user_id/articles/:article_id)
8. FavoriteIdol
- `onClickCancelIdolButton` : Call backend API(DELETE api/mypage/idols/member or group/:idol_id) and redirect to `My Page(/mypage/:id)`
- `onClickFavoriteIdol` : Redirect to `Search Result Page('/search/member/:id' or '/search/group/:id')` of selected Idol.
9. Article
- `onClickDeleteArticleButton`: Call backend API(DELETE api/mypage/articles/member or group/:article_id) and redirect to `My Page(/mypage/:id)`
- `onClickScrapedArticle`: Redirect to `Search Result Page('/search/member/:id' or '/search/group/:id')` of selected article.
10. MyComment
- `onClickMyComment`: Redirect to `Search Result Page('/search/member/:id' or '/search/group/:id')` where my comment at.
11. VideoIndexingEntry
- `onClickCutScenes`: Call backend API (POST /video/scene) and redirect to Scene Cut Result page (/video/result) when getting response.
- `onClickExtractIdol`: Redirect to Search Idol page for video indexing (/video/search)
12. SearchIdolForVideo
- `onClickSearch`: Call backend API (GET /video/search/:keyword) and update search result.
13. SearchResultForVideo
- `onClickIdol`: Call backend API (POST /video/idol) and redirect to Extract Idol Result page (/video/result) when getting response.
- `onClickRequest`: Call backend API (POST /video/request).
14. SceneCutResult
- `onClickSaveSelected`: Call backend API (POST /video/save).
15. ExtractIdolResult
- `onClickShareTimelines`: Call backend API (POST /video/share).
- `onClickSaveSelected`: Call backend API (POST /video/save).
16. IndexedVideo:
- `onClickScene`: Add the scene to selected scenes if the scene is not selected. Remove the scene from selected scenes if it is already seleted. In both cases, play the scene.
17. Signin
- `handleSubmit`: Call backend API (POST api/account/signin) with email & password.
18. Signup
- `handleSubmit`: Call backend API (POST api/account/signup) with email, password, name
19. Header 
- `redirectMain`: Redirect to `Main Page('/')`
- `redirectMyPage`: Redirect to `My Page('/mypage/:id')`
- `handleLogin`: Call backend API (POST api/account/signout)
- `handleLogin`: Ridirect to `Sign In Page('/signin')`




### **Backend Design** <br />

![swpp wireframe (1)](https://user-images.githubusercontent.com/20149216/145837805-aec2a42d-062a-4f15-8ac3-4fb540a24c0c.jpg)

---

## Implementation Plan

 We are going to make planned outcomes for each sprint. There are several features that we should implement. First, we are going to work on basic features. At sprint 2, we focused on designing and planning for our service such as Controllers, Models, and Backend designs. Moreover, we are going to set up skeleton code for our web application by React and Django. In sprint 3, we planned that implement about users’ authentication function and view, and users’ information page (my page). AI module that could be working face recognition and indexing video by scene change is hard and essential part of our project, so we are going to prepare data for training our AI models. At sprint 4, we implement Main page and Search result. At the end of sprint4, the face recognition model and indexing video model will be implemented simply and begin testing. At sprint 5, idols’ ranking algorithm will be applied our service. Finally inspecting for all code used in our project will be done.

Testing is an important step for our project, so unit tests and integration tests are required. Implementation plan is organized in table below, you can check difficulties of each part and when we implemented.

![implementation_plan](https://user-images.githubusercontent.com/20149216/139517081-043a3a30-14c8-41dc-bf3b-ada173609323.jpg)

---

## Testing Plan

All tests will be conducted automatically with the testing frameworks specified below. This strategy will ensure more robust and safer codes along with the entire project sprints.

**Unit Testing**
Every component and module needs to be unit tested before being committed. Code coverage will be kept over 90%. External components(database, JSON requests, etc.) will be mocked in the unit test.

Frontend (React): Jest, Enzyme

Backend (Django): Python Unit Test

**Functional Testing**
Every API will be tested with Jest/Enzyme and Python Unit Test. Our models will be mocked for API tests.

Frontend (React): Jest, Enzyme

Backend (Django): Python Unit Test

**Acceptance & Integration Testing**
We will use Travis CI for the continuous integration and SonarCloud for code quality static analysis.
