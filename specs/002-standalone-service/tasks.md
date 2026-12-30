# Tasks

Status: draft

- [ ] T001 Try the ring rules from the service's records, against the pass conditions in the design, with the machine's name in the worker field. Record the result.
- [ ] T002 Add the records and the database steps. Test one job for each job ID, one open attempt for a job, one attempt that takes a worker copy, one receipt, one redemption and the race for the last place.
- [ ] T003 Add the recovery number and its mark. Test a plain restart, a restored database, two changes at once, a missing mark, a missing number, a reported restore, a restart during a freeze, a second restore, a lost job, a lost attempt whose job is still there, two attempts of one job on two machines, several lost jobs with one worker copy, a job sent again during the freeze, a lost choice, a lost stop, a lost sign-out, a lost out-of-service note, a stop for a permit from before a recovery and a machine without its journal.
- [ ] T004 Add the provisional formats, each taken from the source rules at the recorded revisions. Test that the permit has every listed field.
- [ ] T005 Add the interfaces to the other parts, with a stand-in for each, two launchers, the counting observer and the test clock.
- [ ] T006 Add the start checks: the mode, the identity of each part, a supplied key, a foreign database and a setting that would allow more.
- [ ] T007 Add admission: the approval, a new approval for an existing job, the claim, the ring, the isolation level and the refusal of every kind of job that this version does not run.
- [ ] T008 Add the eligibility of a machine and placement. Test each missing, old or conflicting piece of evidence, a machine that reports no fitting worker copy, two jobs for one worker copy and a returned job that may come back.
- [ ] T009 Add the check of a machine's choice, the sign-out and the sign-in. Test each refused choice, one copy chosen twice, a copy whose earlier work is unproven, a copy used again, several copies at once, an executor that was not tested, a changed choice, a refusal, silence, a cancellation or an expiry meanwhile, a late answer and a lost report.
- [ ] T010 Add the launch, the redemption, the return of an unused permit and the answer to each contact. Test each check on its own, each wrong use of a permit, a repeat before and after expiry, a repeat with another choice, a repeat after a decision, work on a closed attempt and a job that every machine returned.
- [ ] T011 Add results, stops and the three separate facts about a result. Test late, repeated and incomplete results, a result that the responsible domain has not checked, also after a stop, input that arrives late or is refused, a stop at each point of a job and a stop that meets a result.
- [ ] T012 Add held attempts and the operator operations. Test each person who may and may not decide, the alert, a lost machine, a freeze and a further attempt.
- [ ] T013 Stop and start the service at each step of a job and verify one start at most.
- [ ] T014 Run all tests with made-up settings for three kinds of factory.
- [ ] T015 Add a deliberately broken version for each group of tests and verify that the named test fails.
- [ ] T016 List every requirement and scenario of the change with its test. Verify that none is missing.
- [ ] T017 Pass the check on GitHub, with no key and no connection outside the test environment.
- [ ] T018 Move the recorded versions in omniGate after both pull requests have merged.
