### Backend Routes
`GET StaticPagesController#root`<br />

`GET api/user/:id` - info for individual user<br />

`POST api/session` - user sign up<br />
`POST api/session` - log in<br />
`DELETE api/session` - log out<br />

`GET api/channels/:id` - returns specific channel and associated messages<br />
`POST api/channels` - create a new channel<br />
`PATCH api/channels/:id` - update a channel<br />
`POST api/channel/:id/messages`- create a new channel message<br />

`GET api/conversations` - return all conversations for a user<br />
`GET api/conversation/:id` - returns a specific conversation<br />
`POST api/conversations` - create a new conversation<br />
