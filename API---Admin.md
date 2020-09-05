# Admin API

### toggle_auto_prune:

_Example usage:_
```
    let command = {
        "enable": bool
    }

    let res = await fetch(`/v1/admin/${user_id}/toggle_auto_prune?otp=${otp}`, {
        method: 'POST',
        body: JSON.stringify(command),
        headers: {
            'Content-type': 'application/json; charset=UTF-8'
        }
    })
    let rs = await res.json()
```

_Example return payload:_
```
{
    status: 1,
    enabled: true/false
}
```