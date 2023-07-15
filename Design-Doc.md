Codeforces-Author-Analyzer

**Author(s)**: [Aksh Bansal](https://github.com/Aksh-Bansal-dev), [Himanshu Aggarwal](https://github.com/HimanShu0923), [Harshvardhan Singh](https://github.com/Lawful2002), [Jatin Mehra](https://github.com/jatin142002)  
**Status**: Draft

---

# Overview

# Hosting

### Using Amazon AWS for hosting our services.

#### Comparison Between Traditional Hosting and Cloud Hosting Services

| Aspects | Traditional Hosting | Cloud Hosting |
| ------- | ---------------------- | ---------------- |
| **Costing** | You pay a fixed fee for monthly or annual plans, regardless of the amount of resources used | You pay as you go, only for the resources you consume |
| **Performance** | Performance is limited by the hardware specifications of the server | Resources are scalable to manage high-traffic scenarios, ensuring optimal performance |
| **Availability** | Downtime can occur if the server encounters an issue | High uptime and availability are guaranteed, as your site is replicated across multiple servers |
| **Ease of Deployment** | Deployment may require more technical knowledge  | User-friendly interfaces make deployment easier |

#### Conclusion

- While traditional hosting might seem less complicated, it often involves higher costs, lower performance, and less reliability compared to cloud hosting.
- Cloud hosting provides a cost-effective, efficient, and highly reliable solution, with easy deployment processes.
- For personal projects, cloud hosting services, due to their scalability and cost-effectiveness, are usually a better choice.

#### Comparison between AWS, Google Cloud, and Oracle Cloud Services

| Factors | AWS | Google Cloud | Oracle Cloud |
| ------- | --- | ------------ | ------------ |
| **Costing** | Provides AWS Free Tier including 12 months of free, introductory AWS services and short-term trials | Provides Always Free Tier and $300 credit for 90 days | Provides Always Free Tier and $300 credit for 30 days |
| **Performance** | AWS Lambda supports Python and is great for running the backend code periodically. Offers a variety of high-performance databases | Google Cloud Functions supports Python and is great for running your backend tasks. Offers a range of performing databases | Compared to AWS and Google Cloud, offers a less intuitive environment for Python development |
| **Availability** | Extensively available with global coverage. | Slightly less coverage than AWS but is expanding quickly | Though expanding, it's behind AWS and Google Cloud |
| **Ease of Deployment** | AWS Amplify makes it easy to host static web pages. AWS' management console is user-friendly | Google App Engine is a well-documented platform and Cloud Build makes it really easy to deploy your applications | User interface is less easy to use compared to AWS and Google Cloud |

#### Conclusion

 - Both AWS and Google Cloud provide significant support for our project with their services. However, AWS has a mature ecosystem with extensive and well-documented SDKs which can simplify development.

 - The infrastructure of AWS aligns well with our project requirements, providing an efficient hosting solution for both our front and backend.

# Frontend

# Backend

### System Overview

The backend of the system is designed to carry out two primary functions:
1. Accept HTTP requests from the frontend, fetch data from the database, and return the data to the frontend.
2. Periodically fetch and manipulate data from an external API, and then store it in the database for further use.

### Tech Stack
- **Language**: Python
- **Hosting**: AWS
- **Architecture** : Serverless

#### Reasons for using Serverless architecture (AWS lambda) instead of the traditional server-based architecture.
1. **Simplicity and Speed of development**: With AWS Lambda, we can focus on writing my application logic instead of setting up and maintaining a complete web framework.
2. **Scalability**: AWS Lambda automatically scales the application in response to incoming traffic. So we don't have to handle scaling, unlike in traditional backend server setups.
3. **Cost Efficiency**: With AWS Lambda, I only pay for the compute time that we consume. There is no charge when our code is not running. This suited our project requirements better than running and maintaining a full server which has costs even during idle time."

### Data Fetching

The backend needs to fetch the following data from Codeforces API:

 1. Problem details using [problemset.problems](https://codeforces.com/apiHelp/methods#problemset.problems)

   - We need problem name, tags, and contest_ID for each problem
   - This data will be used to populate the problem and tag tables in our database

 2. Contest details using [contest.list](https://codeforces.com/apiHelp/methods#contest.list)

   - We need contest ID, contest name, and contest authors
   - This data will be used to populate the contest and author_contest tables in our database

#### This will ensure our database has the latest contest and problem data from Codeforces API to serve the frontend requests.


# Database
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

### Access Patterns
- get all the problems made by an author
- filter problems based on their tags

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
  rating int,    # difficulty rating
  problem_id int   # used as foreign key for getting tags
  PRIMARY KEY (problem_id)
)

TABLE tag(
  tag string,      # tag associated with the problem like implementation, math, etc.
  problem_id int   
  PRIMARY KEY (problem_id, tag)
)
```
