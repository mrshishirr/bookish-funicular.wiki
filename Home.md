
# Postman Test Snippets

## Pre-request Script

    var valid = ["232"];
    var invalid = ["700", "508"];

    var accountIds = pm.environment.get("accountIds");

    if (!accountIds) {
        accountIds = [...valid, ...invalid];
    }

    var currAccId = accountIds.shift();

    pm.environment.set("accountIds", accountIds);
    pm.environment.set("accountId", currAccId);

## Tests

    var valid = ["232"];
    var invalid = ["700", "508"];
    
    var accountIds = pm.environment.get("accountIds");
    
    if(accountIds && accountIds.length > 0) {
        postman.setNextRequest("/agencies/{agencyId}/grades");
    } else {
       pm.environment.set("accountIds", [...valid, ...invalid]);
    }
    
    var resp = pm.response.text();
    pm.test("Testing response: " + resp, function () {
        if(valid.includes(pm.environment.get("accountIds")))
            pm.expect(resp).not.to.include("error");
        else
            pm.expect(resp).to.include("error");
    })