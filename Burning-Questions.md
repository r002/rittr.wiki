1. When you create a function that retrieves from the db, what is best rs?

Eg.
```
    get_user_by_id : async (id) => {
        let rs = await db.query('SELECT * FROM users WHERE id = $1', [id])
        // console.log(" **** get_user_by_id", rs)
        if (1==rs.payload.length) {
            let user = rs.payload[0]
            user.status = 1
            return user
        }
        rs.status = 0
        return rs
    }
```

Should all functions return a 'status' field? And then should 'user' be a field in the 'payload' field? Or should 'user' just BE the actual payload?

---

2.  Should all GUI methods be invoked via a REST API call?  Eg. Currently, I've already made `promulgate(..)` a REST API call. But should I also make `get_edicts(..)` a REST API call as well? Basically, should all of my core services essentially be exposed as REST API calls? Pros/cons? SoA/micro-services for everything?

---

3.  What are the pros/cons in JS of using objects vs dictionaries? Eg. In `Edict-Service-Test.js` I could pass in an `edict` obj or a dictionary obj with the same fields. Is there a best practice?

---

4.  Intermediary async functions?  Best practice?

---

5.  After logging in with an OTP (that expires in 20min), should user be assigned a longer-lasting session cookie?  Or just use OTP when promulgating?  Is it worth creating a separate `sessions` db table?  Or is `otp` table sufficient for recording/tracking everything? Best practice? (Note that app is currently a SPA. So we don't need to worry about navigation between pages while user is logged in.)

---

6. Are there any security concerns with just passing around the OTP in plaintext around in the GET var?  Use JWT?  Or just use manually generated `crypto.randomBytes(48).toString('base64')` (`auth-serivce.js`)?

---

7.  What is the best practice?  `get_edicts = async (user_id)` or `get_edicts = async (user)` ?  Also should the req obj of the JSON API call be {user_id: xyz} or just xyz?  Standardize to always just make the req obj JSON instead of plain text?

---

8. Should I write tests to test a failed API call?  For example, `get_edicts(..)` with an invalid OTP?

---

9. What is best practice? Load edicts on pageload via controller? Or load via JSON REST API call via AJAX? Eg. `get_edicts(..)`.

---

10. Auth should be checked in the `get_edicts_api(..)` publicly exposed wrapper, correct? Best practice?

---

11. Review best practice for what constitutes a good test. Examples: `get_users(..)` and the api functions.

---

12. When a user follows another user, should that 'follow' be modeled as a standalone 'relationship' (eg. in a 'relationship' db table/model. `/v1/relationships`). Or be modeled in a the context of a user? Eg. `/v1/user/1/alphas`

---

13. If an `alpha relationship` already exists and is attempted to be _**re-added**_, what is the best practice behavior? Reject repeat addition? Overwrite relationship? Inform user? Or should it just always succeed?

    Should the REST API just return `{"status": 1}` ?

---

14. Is a separate `errCode` field necessary? Or is embedding `errCode` inside of `errMsg` sufficient?  Any considerations/concerns for logging?  Or will everything eventually just be grepped anyway?

---

15. How often to refactor and address technical debt?  Eg. In the beginning, I used `:id` and `/route_api/`.  But then starting with `/get_users/`, I started using `/route_auth_api/` and `:uid`.  I haven't returned to change any of the old functions because I don't want to break their tests/refactor.  But eventually, I need to make everything consistent.  When?  Best practice?

---

16. What is the best practice around creating JIRAs?  So far, I've just created a single JIRA (eg. `#6: All UserService functions and tests`) and have literally been committing every single feature and bug-fix that touches UserService against JIRA #6. What is best practice?

---

17. Should `alphas` and `users` be different test suites?

---

18. Should the payload for a `delete`, `post`, or `put` be in the URL string or in the body of the request? Best practice? \
https://stackoverflow.com/questions/5905916/payloads-of-http-request-methods \
https://stackoverflow.com/questions/4191593/is-it-considered-bad-practice-to-perform-http-post-without-entity-body \
https://stackoverflow.com/questions/978061/http-get-with-request-body \
https://dzone.com/articles/rest-api-path-vs-request-body-parameters \
https://dzone.com/articles/do-you-need-put-and-patch


---

19. Heartbeat health checks via REST GET or POST? Each client needs to periodically heartbeat the server (via GET or POST?) to inform the server the client still lives. If client has died, then server can end its SSE connection. \
https://softwareengineering.stackexchange.com/questions/380792/implementing-heartbeat-using-rest-api