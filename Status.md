# Test Parameters

Testing is using these parameters ( from the original stackoverflow question )

```
    sEmployee e;
    e.myName = "Alice";
    e.myCan = {"A","B","C"};
    e.myPayLimit = 35;
    e.myCrateLimit = 2;
    e.myEfficiency = 3;
    e.myPay = 0;
    e.myCrate = 0;
    theEmployees.push_back(e);

    e.myName = "Bob";
    e.myCan = {"A","D"};
    e.myPayLimit = INT_MAX;        // flags no pay limit
    e.myCrateLimit = INT_MAX;
    e.myEfficiency = 2;
    theEmployees.push_back(e);
```

# Graph

![image](https://github.com/user-attachments/assets/143f59e3-5c05-45ba-808b-0a1c8558445f)


# Test budgets

The optimizer is being tested using the following crate budgets. ( These were proposed by @Zevgon as interesting or possibly problematical )

I have added what I believe is an optimal solution.  ( These were suggested by @Zevgon or discovered by testing optimizer code as development took place )

```
Pay Limits: Alice 35, Bob none, 
budget: 20 4 20 20 20
=============
Alice is paid 35
(  20 for crate C  15 for crate A  )
Bob is paid 25
(  20 for crate D  5 for crate A  )
Total Distance 155

Pay Limits: Alice 35, Bob none,
budget: 20 6 20 20 20
=============
Alice is paid 26
(  6 for crate B  20 for crate C  )
Bob is paid 40
(  20 for crate A  20 for crate D  )
Total Distance 158

Pay Limits: Alice 35, Bob none, 
budget: 20 20 20 20 20
=============
Alice is paid 35
(  20 for crate B  15 for crate C  )
Bob is paid 40
(  20 for crate D  20 for crate A  )
Total Distance 185

Pay Limits: Alice 35, Bob none, 
budget: 500 0 0 0 0
=============
Alice is paid 35
(  35 for crate A  )
Bob is paid 465
(  465 for crate A  )
Total Distance 1035
```

# Status  0930 EST 9 Oct 2024

There is a problem with enforcing the crate limit.  The plan is to preferentially pay the high efficiency employees to push the crates which fewer employees are capable of pushing.  The result should be that if a crate cannot be pushed by an efficient employee due to the crate limit that crate can still be pushed by another employee.

Currently the code is not stable, so it has not been pushed to this repository.

# Status  0930 EST 10 Oct 2024

Code is now stable.  

Sub-optimal solution for budget `20 6 20 20 20`  For details see https://github.com/JamesBremner/so79058180/issues/1#issuecomment-2405149422

