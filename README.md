# Dreamhomes-group8
This is Dream Homes project for APAN5310 Spring 2026
Report
1. Executive Summary / Introduction
Dream Homes NYC is a relational database project designed for a New York City real estate brokerage. The company manages residential sales, rentals, agents, clients, contracts, transactions, and commissions, all of which generate large amounts of interconnected data. To support these operations, the company needs a database that can organize information efficiently and support both daily use and business analysis.
Our project proposes a unified relational database that centralizes offices, agents, clients, properties, listings, appointments, offers, contracts, transactions, commissions, and nearby amenities. By combining both the sales and rental sides of the market into one system, the database provides a scalable foundation for reporting and decision-making. Analysts can query the data directly, while managers can review performance through dashboards and summary reports.

2. Problem Statement & Client Scenario
Dream Homes NYC operates in a complex environment that includes both residential sales and rentals. The brokerage must manage records for offices, agents, clients, listings, offers, contracts, transactions, and commissions. As the business grows, handling these records through disconnected files or spreadsheets becomes inefficient and difficult to maintain.
The main challenge is not just storing data, but organizing it in a way that supports the company’s full workflow and business decisions. Management needs to evaluate agent performance, track revenue across offices, identify active property types and neighborhoods, and monitor how offers turn into finalized deals. Without a unified relational system, these tasks are difficult to perform accurately and consistently.
We selected Dream Homes NYC because it offers a rich environment for database design. Its dual-market structure, covering both sales and rentals, creates strong opportunities for meaningful entity design, foreign key relationships, normalization, and analytical reporting.

3. Proposed Solution
To address these needs, we designed a relational database that centralizes Dream Homes NYC’s operational and analytical data into one integrated system. The solution models offices, agents, clients, properties, listings, appointments, offers, contracts, transactions, commissions, and nearby amenities. It supports both sales and rentals while preserving the different business rules associated with each workflow.
This design improves decision-making in several ways. By linking agents to transactions and commissions, management can evaluate performance across offices. By connecting listings, offers, contracts, and completed transactions, the database supports pricing analysis, market trends, and transaction timelines. The unified client structure also allows agents to maintain a clearer view of client history and activity.
In addition, the system improves operational efficiency, scalability, and data integrity. Centralized records reduce duplication, normalized tables support future expansion, and foreign key relationships help maintain consistent and reliable data.

4. Team Structure & Timeline
Our team organized the project across six weeks. In Week 1, we selected Dream Homes NYC as our scenario because it offered a more complex and realistic business environment. In Week 2, we identified the client and defined the main business problems the database should solve.
In Week 3, we began schema design. Jiangbo Shen focused on foundational tables such as offices, agents, and appointments. Mozhenggan Liang worked on the rental-related portion, while Ruosong Jiang handled the sales-related portion. Afterward, the team reviewed the schema together, and Tianchen Shi consolidated the design.
In Week 4, we decided to use AI-generated synthetic data. Jiangbo Shen generated the foundational data, Mozhenggan Liang generated data for properties, listings, offers, and property amenities, and Ruosong Jiang generated data for contracts, transactions, and commissions. Tianchen Shi organized and integrated the dataset.
In Week 5, each member developed three SQL queries, for a total of twelve, and Tianchen Shi built the final dashboards in Metabase. In Week 6, we completed the report and presentation, with each member responsible for specific sections based on their project contributions.

5. Database Schema Design
The Dream Homes NYC schema was designed to organize the brokerage’s operations into a relational structure that supports both daily workflows and analysis. It includes offices, agents, clients, properties, listings, appointments, offers, contracts, transactions, and commissions. The main goal was to centralize data, reduce redundancy, and create a strong foundation for reporting and dashboards.
The schema has four main groups. The first includes offices, agents, clients, and appointments, which support organizational structure and client interaction. A single clients table is used instead of separate buyer, seller, tenant, and landlord tables, which reduces duplication and allows the same client to take different roles in different transactions.
The second group includes properties, listings, amenities, and property_amenities. Properties store stable physical information, while listings store market-related details such as price, status, and listing type. Separating these tables avoids repeating property details. Nearby services such as schools, hospitals, and markets are linked through property_amenities to support location-based analysis.
The third and fourth groups manage offers, contracts, transactions, and commissions. Offers are stored separately from contracts because one listing may receive multiple offers. Separate sale and lease contract tables reflect the different business rules of the two workflows. Transactions record completed outcomes, while commissions track agent earnings and payment status. Overall, the schema follows 3NF by separating stable entities from event-based records and resolving many-to-many relationships with junction tables.

6. ETL / Data Loading Process
6.1 Database Design
This database is designed for a real estate brokerage company that manages offices, agents, clients, properties, listings, offers, appointments, contracts, transactions, and commissions. This database design supports property sale and rental at one integrated system. The main goal of the design is to make the company’s internal data more tidy and accessible, maintaining referential integrity, and allowing the company to track business process from listing to sale or lease. 
6.2 Main Entities
Offices and agents table:
The offices table stores office details such as address and contact information, while the agents table stores agent information and links each agent to an office. This creates a one-to-many relationship where one office can have multiple agents, but each agent belongs to only one office. The foreign key ensures that every agent is associated with a valid office.(See Appendix A1)
Clients table:
The clients table stores all client information. Instead of separate tables for buyers, sellers, tenants, and landlords, a single table is used because a client can take on multiple roles over time. This reduces redundancy and simplifies the design.(See Appendix A2)
Properties, amenities, and property_amanities table:
The properties table stores property details such as location, size, and type. The amenities table stores nearby facilities. Since properties and amenities have a many-to-many relationship, the property_amenities table is used as a bridge to connect them.(See Appendix A3)
Listings table:
The listings table represents properties listed on the market. It connects a property, an owner (client), and an agent. The listing_type attribute distinguishes between sale and rental listings.(See Appendix A4)
Appointments and property-appointment table 
The appointments table records meetings between clients and agents, such as showings or consultations. The property_appointments table links appointments to properties, forming a many-to-many relationship.(See Appendix A5)
Offers table:
The offers table stores offers made by clients for listings. Each offer is associated with one client and one listing, and its status is restricted to pending, accepted, or rejected to ensure consistency.(See Appendix A6)
Sale and lease contract table:
Sale and lease contracts are stored in separate tables because they require different attributes. Sale contracts include buyer, seller, and price, while lease contracts include rent, lease period, and deposit. This design avoids unnecessary null values.(See Appendix A7)
Transaction table:
The transactions table records completed sales or leases. Each transaction is linked to either a sale contract or a lease contract, but not both, ensuring clear and consistent relationships.(See Appendix A8)
Commission table:
The commissions table tracks agent earnings from transactions. Each commission is linked to a transaction and an agent, and both the rate and amount are stored for accurate tracking.(See Appendix A9)
6.3 ERD Relationship Summary(See Appendix B)
1:M: Office-Agent, Agent-Listing, Client-Appointment, Agent-Appointment, Property-Listing, Listing-Offer, Transaction-Commission
M:M: Property-Amenity, Appointment-Property.
1:1: Offer-Contract-Transaction.
6.4 ETL pipeline
The ETL process uses mock data because real-world real estate data is difficult to obtain. In the extract phase, synthetic datasets are generated from CSV files to represent all entities, including offices, agents, clients, properties, listings, appointments, offers, contracts, transactions, and commissions. In the transform phase, since the data is designed specifically for the schema, it is already clean and consistent. Therefore, transformation mainly ensures that the data matches the table structure and business rules. This includes validating values such as positive prices, correct listing types, valid status fields, and proper relationships between tables. In the load phase, data is inserted in an order that respects foreign key dependencies, starting with parent tables (offices, agents, clients, properties) and followed by dependent tables (listings, offers, contracts, transactions, and commissions), ensuring referential integrity.

7. Analytical Procedures and Business Insights
To understand how the Dream Home NYC database can support business decisions, we created ten analytical queries using SQL. These analyses focused on four key areas of the business: sales performance, market demand, pricing trends, and operational efficiency. Each query was designed to answer a practical management question and turn raw data into useful insights. All queries were run in PostgreSQL, and the results were presented through Metabase dashboards.
 7.1 Sales Performance
Query 1. Which agents generated the highest total commissions?
We ranked agents by total commission earned. Results showed commissions were concentrated among a smaller group of top performers, while many agents remained at lower levels. This suggests revenue relies heavily on a few high-performing agents. Management should retain strong performers through incentives and leadership opportunities, while supporting others through coaching and lead redistribution.
(See Appendix C1 for SQL code.)
Query 2. How many total deals were completed by each office?
We counted completed transactions by office. Productivity varied significantly across branches, likely due to market demand, staffing, or lead management differences. This helps leadership allocate recruiting budgets, marketing resources, and operational support more effectively.
(See Appendix C2 for SQL code.)
 Query 3. Which offices had the highest quarterly sales volume?
We measured quarterly sales revenue by office. Some offices closed fewer deals but generated higher revenue through premium properties. This shows transaction count alone does not reflect performance. High-revenue branches may justify more investment, while lower-value branches may need stronger listing strategies.
(See Appendix C3 for SQL code.)
Query 4. How did monthly sales revenue change over time?
Monthly revenue trends showed stronger performance in later months, possibly driven by seasonality or improved execution. Monitoring monthly performance allows management to react faster with promotions, recruiting, and budgeting decisions.
(See Appendix C4 for SQL code.)
7.2 Market Demand
Query 5. Which type of homes sell the fastest?
We compared average selling time across property types. Some categories sold faster, indicating stronger demand or better pricing. Faster turnover improves efficiency and reduces holding time, helping guide listing priorities.
(See Appendix C5 for SQL code.)

 Query 6. How many offers does each listing receive on average?
We analyzed average offers by city. Some markets attracted more buyer competition, creating stronger pricing power. Lower-activity markets may require more aggressive pricing or promotion strategies.
(See Appendix C6 for SQL code.)
7.3 Pricing Trends
Query 7. What is the average listing price by city and property type?
We compared listing prices across cities and home types. New York properties were generally priced higher, while suburban markets were more moderate. This helps agents benchmark pricing and helps management identify premium or price-sensitive markets.
(See Appendix C7 for SQL code.)
Query 8. How did lease revenue change over time?
Lease revenue was smaller than sales revenue but more stable over time. This suggests rentals can provide dependable income when sales activity slows, supporting a balanced business model.
(See Appendix C8 for SQL code.)
7.4 Operational Efficiency and Customer Behavior
Query 9. What percentage of commissions were paid versus still pending?
Most commissions had been paid, while a smaller share remained pending. Pending balances can affect cash flow and agent satisfaction, making this metric useful for finance planning.
(See Appendix C9 for SQL code.)
Query 10. How many properties does a buyer view before making a purchase?
Average viewing counts were relatively low, suggesting buyers were matched efficiently with suitable listings. Rising counts in the future may signal weaker lead qualification or slower conversion.
(See Appendix C10 for SQL code.)
These analytical procedures show that the database can generate practical insights from operational data and support better decision-making across sales, pricing, and performance management.
These analytical procedures show that the database can generate practical insights from operational data and support better decision-making across sales, pricing, and performance management.

8. Metabase Dashboard
8.1 Queries and Dashboard
8.1.1Which agents generated the highest total commissions?(See Appendix D1)
Presented as a vertical bar chart with agent_id on the x-axis and total_commissions on the y-axis. Each bar represents one agent, making it easy to spot high earners at a glance. The bars are orange against a dark background, and the scale reaches up to 250,000.
8.1.2 How many total deals were completed by each office?(See Appendix D2)
Also a vertical bar chart, but here office names are on the x-axis (displayed at an angle for readability) and total completed deals on the y-axis. Blue bars allow quick comparison across the nine offices, with Princeton Valley Realty leading at roughly 30 deals.
8.1.3 Which offices had the highest quarterly sales volume?(See Appendix D3)
Displayed as a donut chart with a bold total figure (144,099,682) at the center. Each slice is color-coded and labeled with both office name and percentage share, making proportional comparisons intuitive at a glance.
8.1.4 How did monthly sales revenue change over time?(See Appendix D4)
A line chart with months on the x-axis (January 2025 through early 2026) and total sales revenue on the y-axis. The purple line with data point markers reveals volatility and an upward trend toward early 2026, peaking near 17 million.
8.1.5 Which type of homes sell the fastest?(See Appendix D5)
A horizontal bar chart with property type (apartment, condo, townhouse, house) on the y-axis and total closed sales on the x-axis. The horizontal orientation makes the category labels easy to read, and apartments and houses clearly lead.
8.1.6 How many offers does each listing receive on average?(See Appendix D6)
A vertical bar chart comparing Stamford, New York, and Jersey City using green bars. The y-axis shows average offers per listing (ranging 0 to 3), and the chart immediately shows Stamford leads slightly with around 2.8 average offers.
8.1.7 What is the average listing price by city and property type?(See Appendix D7)
A multi-line chart with property type on the x-axis and average listing price on the y-axis. Three colored lines represent Jersey City, New York, and Stamford respectively, allowing cross-city comparison across all four property types simultaneously. Jersey City consistently commands the highest prices.
8.1.8 How did lease revenue change over time?(See Appendix D8)
A line chart mirroring the structure of Q7 but tracking total lease revenue (capped around 100,000) over the same monthly timeframe. The yellow line shows high volatility with a sharp spike in early 2026, distinguishing lease behavior from sales trends.
8.1.9 What percentage of commissions were paid versus still pending?(See Appendix D9)
A donut chart showing a simple two-segment split: 64% paid (blue) and 36% pending (red), with the total count of 200 at the center. The two-color design makes the ratio immediately clear without needing to read numbers.
8.1.10 How many properties does a buyer view before making a purchase?(See Appendix D10) 
Presented as a gauge chart with a scale from 0 to 5 and a needle pointing to 1.8. This single-metric format is effective for KPI-style communication, instantly conveying that buyers are relatively decisive — viewing fewer than 2 properties on average before purchasing.
8.2 Benefits of These Dashboards
Operational visibility, Strategic decision-making, Trend detection, Accessibility, and Centralized reporting 
8.3 User Interaction
8.3.1 Two-Tier Access Model: Analysts vs. C-Level Officers
The system separates access into two layers based on technical background and role. Analysts work directly with SQL and Python against the full PostgreSQL backend, writing and modifying queries across all tables as business questions evolve. C-level officers never touch the database directly; instead they consume pre-built Metabase dashboards covering commissions, office productivity, revenue trends, pricing, and buyer behavior, with filtering available through built-in controls requiring no code.
8.3.2 How Analysts Run the Analytical Procedures
Analysts use two complementary tools. PostgreSQL via psql or pgAdmin handles schema management, data validation, and ad hoc querying, with each of the ten procedures saved as a named SQL script that can be run on demand or scheduled as a view. Python via psycopg2 or SQLAlchemy is used for more complex needs such as looping through date ranges, reshaping results into pandas DataFrames, and automating report generation, which is particularly valuable for the time-series queries Q7 and Q8.
8.3.3 How Executives Review Results
Executives access results exclusively through the Metabase dashboard, which connects directly to PostgreSQL and refreshes automatically on a scheduled cycle. The single scrollable view covers all ten business questions through bar charts, donut charts, line charts, horizontal bars, a multi-line pricing chart, and a gauge. Click-through filtering also allows executives to drill down by office or agent without involving an analyst.
8.3.4 Tools and Programming Languages Implemented
The system relies on five integrated layers. PostgreSQL handles all data storage and integrity. SQL powers all ten analytical procedures and ad hoc analysis. Python, through psycopg2, SQLAlchemy, and pandas, manages automation, reshaping, and batch processing. Metabase serves as the executive-facing BI layer with scheduled refreshes and interactive filtering. The ETL pipeline uses Python and CSV files to extract, transform, and load mock data into PostgreSQL in the correct dependency order.
8.3.5 Benefits of Using a Programming Language for Database Actions
Python delivered five concrete advantages alongside SQL. Automation eliminated the need to re-run recurring queries like Q7 manually. Data transformation through pandas simplified calculations such as average days on market for Q5 that would otherwise require nested subqueries. Reproducibility improved because version-controlled scripts ensure consistent logic across all analysts. Error handling became more robust as Python wrappers caught and logged constraint violations during the ETL load. Scalability was also strengthened, as parameterized scripts can handle growing data volumes simply by adjusting batch sizes or connection settings.
8.3.6 Can Non-Technical Personnel Interact with the Database?
Yes, and this was an intentional design goal. Non-technical staff including office managers, sales directors, and HR personnel interact entirely through Metabase, with no SQL or programming knowledge required. They can browse the dashboard in any browser, apply point-and-click filters, export charts, and subscribe to scheduled email snapshots. For deeper exploration, Metabase's Question Builder allows users to build custom charts visually without writing any code, ensuring the database delivers value across the entire organization.

9. Performance & Redundancy considerations
To improve performance, we plan to add indexes on frequently used columns such as dates, city, and agent IDs so that queries run faster, especially for large datasets and dashboard reports. This will help reduce query time and make the system more responsive for both analysts and dashboards. For redundancy and reliability, we will keep backup copies of the data as CSV files and also use PostgreSQL backup tools to regularly save the database. This ensures that even if there is a system failure or data loss, the data can be restored quickly without major impact.

10. Conclusion
The goal of Dream Home NYC was to create a practical relational database system that helps a real estate brokerage manage operations more efficiently and improve decision-making. Instead of relying on scattered records, the company now has a centralized platform for listings, clients, agents, contracts, transactions, and commissions.
We achieved this by building a 14-table PostgreSQL database in Third Normal Form (3NF), which reduced redundancy, improved data consistency, and made reporting more efficient. A Python-based ETL process was also developed to generate, clean, and load data into the system.
The database also produced useful business insights through SQL analysis. Our queries identified top-performing agents, compared office productivity, tracked revenue trends, analyzed pricing differences, and measured customer behavior. These findings can support better staffing, pricing, and planning decisions.
Interactive Metabase dashboards were created so managers can review KPIs and trends easily, while analysts can perform deeper analysis when needed.
Overall, this project shows how a well-designed RDBMS can turn operational data into a valuable business asset. Dream Home NYC benefits from faster reporting, stronger decisions, and a scalable system for future growth.

11.Appendix
11.1 Appendix A SQL Table Creation Scripts


CREATE TABLE offices (
       office_id SERIAL PRIMARY KEY,
       office_name VARCHAR(255) UNIQUE NOT NULL,
       street VARCHAR(255) NOT NULL,
       city VARCHAR(255) NOT NULL,
       state VARCHAR(255) NOT NULL,
       zip_code VARCHAR(5) NOT NULL,
       phone VARCHAR(10) NOT NULL,
       email VARCHAR(255) NOT NULL
);
CREATE TABLE agents (
       agent_id SERIAL PRIMARY KEY,
       office_id INT NOT NULL,
       first_name VARCHAR(255) NOT NULL,
       last_name VARCHAR(255) NOT NULL,
       phone VARCHAR(10) NOT NULL,
       email VARCHAR(255) UNIQUE NOT NULL,
       hire_date DATE NOT NULL,
       FOREIGN KEY (office_id) REFERENCES offices(office_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT
 );
Appendix A1


CREATE TABLE clients (
       client_id SERIAL PRIMARY KEY,
       first_name VARCHAR(255) NOT NULL,
       last_name VARCHAR(255) NOT NULL,
       phone VARCHAR(10) NOT NULL,
       email VARCHAR(255) UNIQUE NOT NULL
);
Appendix A2


CREATE TABLE properties (
       property_id SERIAL PRIMARY KEY,
       street VARCHAR(255) NOT NULL,
       city VARCHAR(255) NOT NULL,
       state VARCHAR(255) NOT NULL,
       zip_code VARCHAR(5) NOT NULL,
       property_type VARCHAR(50),
       bedrooms INT NOT NULL,
       bathrooms INT NOT NULL,
       square_feet INT NOT NULL,
       year_built INT NOT NULL,
       description TEXT,
       CHECK (bedrooms IS NULL OR bedrooms >= 0),
       CHECK (bathrooms IS NULL OR bathrooms >= 0),
       CHECK (square_feet IS NULL OR square_feet > 0)
);
CREATE TABLE amenities (
       amenity_id SERIAL PRIMARY KEY,
       name VARCHAR(255) NOT NULL,
       type VARCHAR(255) NOT NULL,
       street VARCHAR(255) NOT NULL,
       city VARCHAR(255) NOT NULL,
       state VARCHAR(255) NOT NULL,
       zip_code VARCHAR(5) NOT NULL
);
CREATE TABLE property_amenities (
       property_id INT NOT NULL,
       amenity_id INT NOT NULL,
       distance_km DECIMAL(5,2),
       PRIMARY KEY (property_id, amenity_id),
       FOREIGN KEY (property_id) REFERENCES properties(property_id)
           ON UPDATE CASCADE
           ON DELETE CASCADE,
       FOREIGN KEY (amenity_id) REFERENCES amenities(amenity_id)
           ON UPDATE CASCADE
           ON DELETE CASCADE,
       CHECK (distance_km IS NULL OR distance_km >= 0)
);
Appendix A3


CREATE TABLE listings (
       listing_id SERIAL PRIMARY KEY,
       property_id INT NOT NULL,
       owner_client_id INT NOT NULL,
       agent_id INT NOT NULL,
       listing_type VARCHAR(10) NOT NULL,
       listing_price DECIMAL(15,2) NOT NULL,
       listing_date DATE NOT NULL,
       status VARCHAR(50) NOT NULL,
       FOREIGN KEY (property_id) REFERENCES properties(property_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (owner_client_id) REFERENCES clients(client_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (agent_id) REFERENCES agents(agent_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       CHECK (listing_type IN ('sale', 'rental')),
       CHECK (status IN ('active', 'pending', 'closed', 'withdrawn')),
       CHECK (listing_price > 0)
);
Appendix A4

CREATE TABLE appointments (
       appointment_id SERIAL PRIMARY KEY,
       client_id INT NOT NULL,
       agent_id INT NOT NULL,
       appointment_time TIMESTAMP NOT NULL,
       status VARCHAR(50) NOT NULL,
       notes TEXT,
       FOREIGN KEY (client_id) REFERENCES clients(client_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (agent_id) REFERENCES agents(agent_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       CHECK (status IN ('scheduled', 'completed', 'canceled'))
);

CREATE TABLE property_appointments (
       appointment_id INT NOT NULL,
       property_id INT NOT NULL,
       feedback TEXT,
       PRIMARY KEY (appointment_id, property_id),
       FOREIGN KEY (appointment_id) REFERENCES appointments(appointment_id)
           ON UPDATE CASCADE
           ON DELETE CASCADE,
       FOREIGN KEY (property_id) REFERENCES properties(property_id)
           ON UPDATE CASCADE
           ON DELETE CASCADE
);
Appendix A5
CREATE TABLE offers (
       offer_id SERIAL PRIMARY KEY,
       listing_id INT NOT NULL,
       offer_client_id INT NOT NULL,
       offer_price DECIMAL(15,2) NOT NULL,
       offer_date DATE NOT NULL,
       status VARCHAR(50) NOT NULL,
       FOREIGN KEY (listing_id) REFERENCES listings(listing_id)
           ON UPDATE CASCADE
           ON DELETE CASCADE,
       FOREIGN KEY (offer_client_id) REFERENCES clients(client_id)
           ON UPDATE CASCADE
           ON DELETE CASCADE,
       CHECK (offer_price > 0),
       CHECK (status IN ('pending', 'accepted', 'rejected'))
);
Appendix A6


CREATE TABLE sale_contracts (
       sale_contract_id SERIAL PRIMARY KEY,
       listing_id INT NOT NULL,
       offer_id INT UNIQUE,
       buyer_id INT NOT NULL,
       seller_id INT NOT NULL,
       agent_id INT NOT NULL,
       contract_date DATE NOT NULL,
       agreed_price DECIMAL(15,2) NOT NULL,
       status VARCHAR(50) NOT NULL,
       FOREIGN KEY (listing_id) REFERENCES listings(listing_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (offer_id) REFERENCES offers(offer_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (buyer_id) REFERENCES clients(client_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (seller_id) REFERENCES clients(client_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (agent_id) REFERENCES agents(agent_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       CHECK (agreed_price > 0),
       CHECK (status IN ('pending', 'signed', 'closed', 'canceled'))
);
CREATE TABLE lease_contracts (
       lease_contract_id SERIAL PRIMARY KEY,
       listing_id INT NOT NULL,
       offer_id INT UNIQUE,
       tenant_id INT NOT NULL,
       landlord_id INT NOT NULL,
       agent_id INT NOT NULL,
       contract_date DATE NOT NULL,
       lease_start_date DATE NOT NULL,
       lease_end_date DATE NOT NULL,
       monthly_rent DECIMAL(15,2) NOT NULL,
       security_deposit DECIMAL(15,2) NOT NULL,
       status VARCHAR(50) NOT NULL,
       FOREIGN KEY (listing_id) REFERENCES listings(listing_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (offer_id) REFERENCES offers(offer_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (tenant_id) REFERENCES clients(client_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (landlord_id) REFERENCES clients(client_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (agent_id) REFERENCES agents(agent_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       CHECK (monthly_rent > 0),
       CHECK (security_deposit >= 0),
       CHECK (lease_end_date >= lease_start_date),
       CHECK (status IN ('pending', 'signed', 'active', 'terminated', 'expired'))
Appendix A7
CREATE TABLE transactions (
       transaction_id SERIAL PRIMARY KEY,
       listing_id INT NOT NULL,
       agent_id INT NOT NULL,
       transaction_type VARCHAR(20) NOT NULL,
       final_amount DECIMAL(15,2) NOT NULL,
       transaction_date DATE NOT NULL,
       sale_contract_id INT UNIQUE,
       lease_contract_id INT UNIQUE,
       FOREIGN KEY (listing_id) REFERENCES listings(listing_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (agent_id) REFERENCES agents(agent_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (sale_contract_id) REFERENCES sale_contracts(sale_contract_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       FOREIGN KEY (lease_contract_id) REFERENCES lease_contracts(lease_contract_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       CHECK (transaction_type IN ('sale', 'lease')),
       CHECK (final_amount > 0),
       CHECK (
           (transaction_type = 'sale' AND sale_contract_id IS NOT NULL AND lease_contract_id IS NULL)
           OR
           (transaction_type = 'lease' AND lease_contract_id IS NOT NULL AND sale_contract_id IS NULL)
       )
);
Appendix A8
CREATE TABLE commissions (
       commission_id SERIAL PRIMARY KEY,
       transaction_id INT NOT NULL,
       agent_id INT NOT NULL,
       commission_rate DECIMAL(5,2) NOT NULL,
       commission_amount DECIMAL(15,2) NOT NULL,
       paid_date DATE,
       status VARCHAR(50) NOT NULL,
       FOREIGN KEY (transaction_id) REFERENCES transactions(transaction_id)
           ON UPDATE CASCADE
           ON DELETE CASCADE,
       FOREIGN KEY (agent_id) REFERENCES agents(agent_id)
           ON UPDATE CASCADE
           ON DELETE RESTRICT,
       CHECK (commission_rate >= 0),
       CHECK (commission_amount >= 0),
       CHECK (status IN ('pending', 'paid', 'canceled'))
);
Appendix A9
11.2 Appendix B ER Diagram

11.3 Appendix C Full Analytical Queries

Appendix C1

Appendix C2

Appendix C3

Appendix C4

Appendix C5

Appendix C6

Appendix C7

Appendix C8

Appendix C9

Appendix C10









11.4 Appendix D Dashboard Screenshots

  Appendix D1 					    Appendix D2








   Appendix D3				            	    Appendix D4

  Appendix D5					    Appendix D6

  Appendix D7				 	    Appendix D8

  Appendix D9					    Appendix D10

11.5 Appendix E Github Link
https://github.com/jiangruosong0210/Dreamhomes-group8
