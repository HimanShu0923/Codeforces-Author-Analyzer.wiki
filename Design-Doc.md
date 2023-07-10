Codeforces-Author-Analyzer

**Author(s)**: [Aksh Bansal](https://github.com/Aksh-Bansal-dev), [Himanshu Aggarwal](https://github.com/HimanShu0923), [Harshvardhan Singh](https://github.com/Lawful2002), [Jatin Mehra](https://github.com/jatin142002)  
**Status**: Draft

---

## Overview


## Frontend

## Backend

## Database
For storage, we have 2 options - Relational database and Non-relational database. 
#### Relational Database 
Pros
- fast and simple to run complex queries with multiple joins
- data is normalized

Cons
- not as scalable as a non-relational database

#### Non-relational Database
Pros
- more scalable as compared to relational databases

Cons
- should have well-defined access patterns to avoid data duplication

#### Conclusion
We will go with a relational database as scalability is not our biggest concern. Also, we might add new features which require different access patterns and this will lead to data duplication in non-relational databases.

We will use [Planetscale](https://planetscale.com/) which offers managed MySQL databases and has a free tier with 5 GB storage.
Reference for pricing details: [link](https://planetscale.com/pricing)

### Schema
```
TABLE author_contest(
  author varchar,  # Author's username
  contest_id int
  PRIMARY KEY (author, contest_id)
)

TABLE problem(
  contest_id int,  
  index string,    # Index of problem. Note: we can also store `problem_url` instead if we don't require `index` anywhere
  name string,     # Problem name
  points float,    # difficulty rating
  problem_id int   # used as foreign key for getting tags
  PRIMARY KEY (problem_id)
)

TABLE tag(
  tag string,      # tag associated with the problem like implementation, math, etc.
  problem_id int   
  PRIMARY KEY (problem_id, tag)
)
```
