## Getting Started
- Get local development setup
  - `git clone git@github.com:mikechau/react-training-ums.git`
  - `cd react-training-ums && npm install`
- Start Server
  - `npm run server`
  - [http://localhost:9999](http://localhost:9999)

## Review
- package.json
- webpack

## Develop
- Build out initial layout for application
- React Router

### Initial application layout
```
+----------------------------------------------------------------------+
|                                                                      |
| Navbar                                                               |
|                                                                      |
+----------------------------------------------------------------------+
|                                                                      |
| Page                                                                 |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
|                                                                      |
+----------------------------------------------------------------------+
```

### React Router
Examples:
 - https://github.com/rackt/react-router/blob/master/docs/guides/overview.md
 - https://github.com/rackt/react-router/tree/master/examples

#### App > HomePage > View (Nested root)

```js
<Route name='app' handler={App} path={`${ROOT_PATH}/?`}>
  <Route handler={HomePage}>
    <DefaultRoute
      handler={createAsyncHandler(DashboardView, 'Dashboard')}
    />

    <Route
      name='dashboard'
      path='dashboard/?'
      handler={createAsyncHandler(DashboardView, 'Dashboard')}
    />

    <Route
      name='projects'
      path='projects/?'
      handler={createAsyncHandler(ProjectsView, 'Projects')}
    />
  </Route>
</Route>
```

#### App > ProfilesRoot (No Handler) > Profiles (Index) / Profile (Show)
```js
<Route
  name='profile'
  path=':username/?'
  handler={createAsyncHandler(ProfilePage, 'Profile')}
>
  <DefaultRoute handler={Placeholder} />
  <Route name='profile_projects' handler={Placeholder} path='projects/?' />
  <Route name='profile_activity' handler={Placeholder} path='activity/?' />
  <Route name='profile_user_details' handler={Placeholder} path='user-details/?' />

  <Redirect from='edit/?' to='settings' />
</Route>
```

---

## Assignment:

1. Fork the repo
2. Start building the initial application layout (navbar and home page).
   - Nav bar should have a brand, call it 'UMS'
   - Nav bar should have 3 links next to the brand:
     - Home
     - Users
     - My Profile
3. Try to use some [react-bootstrap](http://react-bootstrap.github.io/components.html)
4. Add react-router handlers for `NotFoundRoute` (create a custom 404 page).

### Reading:

1. [react-router](http://rackt.github.io/react-router/#Router Overview)
2. [react-bootstrap](http://react-bootstrap.github.io/components.html)
3. [react-router-bootstrap](https://github.com/mtscout6/react-router-bootstrap)
