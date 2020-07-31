## Authenticated REST GET API:

### Get all edicts for a user:
http://localhost:5000/v1/user/1/edicts?otp=mock_otp_for_tests_good_until_2021

### Get all users in the system (deprecated):
http://localhost:5000/v1/users?uid=1&otp=mock_otp_for_tests_good_until_2021

### Get all alphas for a user:
http://localhost:5000/v1/user/1/alphas?otp=mock_otp_for_tests_good_until_2021

### Get all others (non-followed users) for a user:
http://localhost:5000/v1/user/1/others?otp=mock_otp_for_tests_good_until_2021

### Get unified EdictStream for a user:
http://localhost:5000/v1/user/1/edictstream?otp=mock_otp_for_tests_good_until_2021

```
{
   status: 1,
   edictstream: [
      {
         id: 4,
         user_id: 2,
         name: "Alice",
         law: "Alice Edict Seed #2.",
         created_on: "2020-07-31T05:13:26.707Z"
      },
      {
         id: 3,
         user_id: 2,
         name: "Alice",
         law: "Alice Edict Seed #1.",
         created_on: "2020-07-31T05:13:26.706Z"
      }
   ]
}
```