---
layout: post
title: "How to Write API Test Code in Node.js"
category: done
lang: en
ref: test-code-in-nodejs
---

### Period: 2022.04.02 ~ 2022.05.24

### Background
- API testing was taking too long.
- Getting basic I/O alignment right took surprisingly long — a single typo or null-handling issue meant manually filling out 15 required fields in the frontend just to fire one POST request again.
- DB cleanup was excessive. Sometimes it was faster to start from scratch than to clean up. No auto-rollback was implemented.

### Goals
- A test environment that works without a frontend, with test cases clearly organized.
- Reduce communication overhead with the frontend team for basic edge cases (null, empty string, default values).
- Ensure test independence across 3+ APIs.

### Solution
- **Mocha**: Node.js unit test framework. Learned about it from a junior intern.
- **Supertest**: API-level testing on top of Mocha. Spins up an Express server and verifies actual responses. The days of shooting blind requests and digging through logs are over.

### Implementation
- Used `mocha-steps` with `--require mocha-steps` to test sequential async.waterfall steps within a single API.
- Used `.should.have.property('body').that.includes.all.keys([...])` to validate response keys — just list the variable names comma-separated inside the array.

```js
describe("database with swagger", function () {

    step ("#1-1 Get token for e-contract", (done) => {
        esignon.getToken(function(err, result) {
            if(err) {return done(err)};
            result.should.have.property('body').that.includes.all.keys(["access_token"]);
            esignonToken = result.body.access_token;
            done();
        })
    });

    step ("#1-2 Create e-contract", (done) => {
            console.log(esignonToken);
            console.log(contractId);
            esignon.newContract(esignonToken, contractId, config.partnerInput, (createContractError, createContractRes) => {
                if (createContractError) {
                    callback(createContractError)
                } else {
                    console.log(createContractRes)
                    let body = createContractRes.body

                    if(err) {return done(err)};
                    assert.equal(result.header.result_msg, "Work Flow가 시작됩니다.");
                    result.should.have.property('body').that.includes.all.keys([
                        'memb_email',
                        'workflow_id',
                        'workflow_name',
                        'play_url',
                        'next_play_user',
                        'next_play_user_name',
                        'token'
                    ]);
                    contractInfo = {
                        contractId : contractId,
                        partnerId : partnerId,
                        workflowId : result.body.workflow_id,
                        name : result.body.workflow_name,
                        url : result.body.play_url,
                        next_play_user : result.body.next_play_user,
                        next_play_user_name : result.body.next_play_user_name
                    }
                    done();
                }
            })
    });

    ...
});
```

### Results
- **Test cases clearly organized**: success. Given our message-queue-based stack where inputs were passed around by word of mouth, having a mocha file made handover much easier.
- **I/O convenience**: half success. Variable names changed too frequently in our culture — updating actual code, frontend, dependencies, and test code in sync was hard, and some things inevitably fell out of sync.
- **API independence**: failed. This project used async.waterfall inside a single API, making my test code "over-modularized" for the use case. It didn't work well for end-to-end API testing, but worked great for isolated modules like the email sender.

### Takeaways
- Great fit for projects that wrap many third-party APIs.
- Keep code simple — simple code is easy to test.
- Define test cases from the input perspective first. Most blockers here came from unexpected input changes or node_module version issues.
- Building a server that intentionally surfaces meaningful errors may be more productive than writing API test code.
