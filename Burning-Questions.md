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