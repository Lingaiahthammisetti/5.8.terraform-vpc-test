# Terraform VPC creation  and VPC Peering

vpc name:expense
Internet Gateway:expense
Internet gateway attached to vpc.

creating subnets in expense vpc:
1. expense-public-us-east-1a
2. expense-public-us-east-1b
3. expense-private-us-east-1a
4. expense-private-us-east-1b
5. expense-database-us-east-1a
6. expense-database-us-east-1b

Creating route tables:
1. expense-public-route
2. expense-private-route
3. expense-database-route

Note: public routes become public only attached to Internet gateway. then public subnets are associated to public routes. 
select expense-public-route -> Routes -> edit routes --> Add Route 0.0.0.0/0 and Internet Gateway --> save changes.
1. expense-public-route

public subnets are associated to public routes.
select expense-public-us-east-1a -->Route table --> Edit route table association --> Select the public Route table ID  --> Save.
1. expense-public-us-east-1a
2. expense-public-us-east-1b

Similarly private and database routes attached to NAT gatway and then private subnets are associated to private routes.
select expense-private-route -> Routes -> edit routes --> Add Route 0.0.0.0/0 and NAT Gateway --> save changes.
2. expense-private-route
3. expense-database-route

private or database subnets are associated to private routes.
select expense-private-us-east-1a -->Route table --> Edit route table association --> Select the private Route table ID  --> Save.
3. expense-private-us-east-1a
4. expense-private-us-east-1b
5. expense-database-us-east-1a
6. expense-database-us-east-1b

# VPC Peering
pin code is similar to VPC CIDR
expense vpc is requester
default vpc is accepter

peering from expense vpc to default vpc.
expense vpc cidr (10.0.0.0/16)
default vpc cidr (172.31.0.0/16)
default vpc need to accept  peering request from expense vpc. Go to Actions and accept the request.

We will attach peering in route tables. I want to attach vpc peering in private route table.

select expense-private-route -> Routes -> edit routes --> Add Route --> default vpc cidr value 172.31.0.0/16 and peering connection and its id value--> save changes.
if want to add public and database and follow same steps.

When we create a vpc, a main route table 'Main' created. which table called a default route table.
Now We will add routing to default value from expense vpc.

select expense-private-route -> Routes -> edit routes --> Add Route --> expense vpc cidr value 10.0.0.0/16 and peering connection and its id value--> save changes.

