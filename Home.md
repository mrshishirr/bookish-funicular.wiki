Welcome to the bookish-funicular wiki!

    var valid = ["232"];
    var invalid = ["700", "508"];

    var accountIds = pm.environment.get("accountIds");

    if (!accountIds) {
        accountIds = [...valid, ...invalid];
    }

    var currAccId = accountIds.shift();

    pm.environment.set("accountIds", accountIds);
    pm.environment.set("accountId", currAccId);

