# Laravel

## Creating a token

It's possible to create a Personal Access Token for OAuth login using Tinker

```php
> art tinker
>>> Auth::loginUsingId(1)
=> SimCore\Entities\Models\User {#4408
     id: 1,
     username: "username",
     firstname: "User",
     lastname: "Name",
     role: 50,
     learner_type_id: null,
     learner_experience: 0,
     phone: "",
     license_accepted: "2018-03-01 21:10:15",
     userstatus_id: 5,
     user_options: null,
     profile_title: "HBIC",
     profile_about_me: null,
     profile_is_public: 1,
     title: null,
     user_title_id: null,
     other: null,
     institution_unit_id: null,
     external_id: "",
     sync_id: 0,
     logged_in_at: "2020-10-29 18:20:59",
   }
>>> Auth::user()->createToken('meow')
=> Laravel\Passport\PersonalAccessTokenResult {#4446
     +accessToken: "redacted",
     +token: Laravel\Passport\Token {#4430
       id: "8c5cd9b718b5ae6f98024c6cbfeefc3abd03a664fe5e117910dc029f435d4b5b3a944ef2237f29d2",
       user_id: 1,
       client_id: 7,
       name: "meow",
       scopes: "[]",
       revoked: 0,
       created_at: "2020-11-09 23:41:16",
       updated_at: "2020-11-09 23:41:16",
       expires_at: "2021-11-09 23:41:16",
     },
   }
```