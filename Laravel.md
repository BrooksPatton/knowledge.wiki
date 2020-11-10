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
     +accessToken: "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6IjhjNWNkOWI3MThiNWFlNmY5ODAyNGM2Y2JmZWVmYzNhYmQwM2E2NjRmZTVlMTE3OTEwZGMwMjlmNDM1ZDRiNWIzYTk0NGVmMjIzN2YyOWQyIn0.eyJhdWQiOiI3IiwianRpIjoiOGM1Y2Q5YjcxOGI1YWU2Zjk4MDI0YzZjYmZlZWZjM2FiZDAzYTY2NGZlNWUxMTc5MTBkYzAyOWY0MzVkNGI1YjNhOTQ0ZWYyMjM3ZjI5ZDIiLCJpYXQiOjE2MDQ5NjUyNzYsIm5iZiI6MTYwNDk2NTI3NiwiZXhwIjoxNjM2NTAxMjc2LCJzdWIiOiI5OTI1Iiwic2NvcGVzIjpbXX0.AL7gWZ0IssHQJi-svDVbEiyz2nlG7x3k1MzyTIOiDJeYElvrcvjx2UaFr44HUBDDZimkSlMC8iSenF-w4GAw8MkZKzwhmavcIZ6NRsbcUO96nn7mv0SfjyWLhX1be8HBuejytsg_zKSqXK5DSgwUAOI1G2-TLdBDW8zFCiM1DhvIxGeg0VxA6GYC6l3erk8LlhbgIVWk8iM9B3XvfjyOZr0SR6z7WXUT3LpSoMvVkwtvPupGWhB2lcMFlrO2ubJM5QoCAo6NXSAq6soofvpTLcD6MgVwMjq6A4lQyvkNQxxQ1Nq-D_WIzthquY6d3D2P7C-5BdgDKRswE8kDwJ0i4Q3IEMC2GOqMwCqd-hFtvUP6VacMJk5-8azqcxI3BDbUlIpZZHZoNsYf6Yto3-Q-SttnObFalg7NOEHNiZ8qwKZiMz3cBf-7dEKUZbtsgu5UYDWXK3GiDUjXv-ckDGjMpZOqQ8bpj7QVPbvjWJHKb-4OzOCQbgX5tiXVA2LLPvuuNEjOT2ZLmrebfrLxx321ytlCsjf5hGCa1B6fEWAq4bxrIrR4GTm-9ZTA2RRBUqhmL8OddKr4wZNL4cgt3NIOps8jiQ6O7izpu9GAAcnGX89-BmwB4ucNiKHS2kvmoPbD4rH6TJjjIEDt_OUHg5sYAeODqiaVADGXW9MmruB2nSQ",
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