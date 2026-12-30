# Can a Multi-AZ standby take your reads? | AWS SAA-C03

A ticketing site has two problems. A reporting query slows down checkout, and an outage in one Availability Zone could stop sales. The team says, “We already have Multi-AZ.” What would you check first?

**Play in five minutes.** Write down a letter and the phrase that decided it. Open each answer only after you commit. Give yourself one point for the choice and one for the reason.

## 1 · Find the missing detail

The console shows an RDS for PostgreSQL **Multi-AZ DB instance** with one standby. Reports can lag by a minute. Keep the existing deployment and move reporting queries off the writer.

- A. Send reports to the standby endpoint.
- B. Add a read replica and route reports to its endpoint.
- C. Increase the writer's instance size.

<details>
<summary>Show the architecture decision</summary>

**B.** The decisive words are “DB instance” and “off the writer.” The single standby supports failover and cannot serve reporting queries. Scaling up still runs both workloads on the writer. Replication is asynchronous, so monitor lag. A replica alone cannot guarantee a hard one-minute freshness limit.

</details>

## 2 · Change just the deployment

The same site now runs a **Multi-AZ DB cluster** with two readable replicas. Reporting opens many short connections. Which choice uses existing capacity and avoids pinning reports to a single replica?

- A. Use the cluster's reader endpoint for the reporting connection pool.
- B. Configure one reader's instance endpoint in every reporting worker.
- C. Keep reports on the writer until failover.

<details>
<summary>Show why the answer changed</summary>

**A.** The cluster has readable instances. The reader endpoint distributes new connections across them. A single long-lived connection can still send all its queries to one reader. B would make that concentration deliberate. C leaves checkout and reporting competing on the same instance.

</details>

## 3 · Change the freshness requirement

The customer has just paid. The next request must display the committed order immediately. The application must query the database again. Where should that one read go?

- A. A random reader, since the deployment spans three zones.
- B. A reader after a fixed 200 ms sleep.
- C. The writer, using a new transaction after the commit succeeds.

<details>
<summary>Show the consistency decision</summary>

**C.** The clue is “immediately.” A reader may still be applying changes. A fixed delay guesses at the lag. Keep the confirmation read on the writer and leave the less time-sensitive reports on readers.

</details>

## 4 · Change the failure

At 14:05 an operator commits a mistaken deletion. The business wants a copy of the database as it was at 14:04. Automated backups are enabled and 14:04 falls inside the restorable window. Which action gives the team a safe place to inspect the missing rows?

- A. Fail over to a standby.
- B. Restore to 14:04 as a separate database and validate the data there.
- C. Reconnect to the reader endpoint.

<details>
<summary>Show the recovery decision</summary>

**B.** Replication can carry a valid deletion to the other instances. A failover changes which instance serves writes. Point-in-time recovery lets you examine an earlier state. Reconcile later legitimate orders before deciding what to copy back.

</details>

## Review your misses

| Missed | Question to ask next time |
| --- | --- |
| 1 | Is the standby actually readable? |
| 2 | What does the endpoint distribute, connections or queries? |
| 3 | How stale can this particular response be? |
| 4 | Do I need another healthy instance or an earlier copy of the data? |

Try explaining all four decisions without using the word “availability.” A score out of eight measures this exercise only.

### Check the AWS documentation

- [Multi-AZ deployment types](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
- [Point-in-time recovery](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)

### Practice across domains

CloudExamPro created these independent study scenarios with AI assistance. They are original exercises and have no affiliation with AWS. Our [free 25-question SAA-C03 practice exam](https://cloudexampro.com/aws-solutions-architect-associate-saa-c03/?utm_source=github&utm_medium=referral&utm_campaign=p2_saa_architecture&utm_content=rds_drills) takes 50 minutes and includes domain feedback. We also offer optional paid exams.
