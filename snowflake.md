# Snowflake Guide

Contents

- [Creating users](#creating-users)
- [Version control](#version-control)
    - [Creating new objecs](#new-objects)
    - [Github PRs](#github-review-process)
    - [Pull request time expectations](#timeline-expectations)
- [Production tables](#production-tables)
- [Views](#views)
- [Loading data](#loading-data)



### Creating users

To create a human user, the useradmin role must be used to create the user through the UI. Roles should be granted based on the principle of least privilege, ensuring each user has only the access necessary to perform their job functions.

Service account creation must be performed by a user with platform-admin rights, using the designated [service account creation script](create_snowflake_service_account.md).

### Version control

###### When to use version control

Definition of and changes to Snowflake objects are managed through a [version control](https://github.com/asicsdigital/snowsql-jobs/blob/master/version_control.py) system in snowsql-jobs. When a Snowflake object's definition has changed, snowsql-jobs will automatically run the script once the pull request is merged into the master branch. Ideally, all Snowflake objects should be version controlled, aside from any dev entities and exceptions. You can find all definitions [here](https://github.com/asicsdigital/snowsql-jobs/tree/master/jobs/snowflake).

Snowflake objects are organized by Snowflake account. Those accounts are:

- asics-runkeeper
- asics-analytics
- asics-global

### New objects

Create a new directory for any new objects for the account in which you're looking to deploy (if there's not already a directory for your new object). Any working sql files will be recognized by the Github workflow and subsequently run. 

###### Example objects (not an exhaustive list):

- dynamic tables (ensure the definition utilizes `create or replace` and `copy grants`)
- views (ensure the definition utilizes `create or replace` and `copy grants`)
- comments
- stages
- masking policies
- file formats
- procedures
- functions
- grants
- shares
- warehouses

###### When **NOT** to use Version Control

You must **NEVER** use version control for any objects that contain Personally Identifiable Information. Some examples of this include **users**, which would expose email addresses. It's also not strictly necessary to version control objects that are infrequently created / edited; an ADI engineer will determine whether this is the case. 

###### Testing

To preview what script(s) would be run by snowflake version control before merging into the master branch, merge the feature branch into the **staging-release** branch. In [Github actions](https://github.com/asicsdigital/snowsql-jobs/actions), click into the staging-release run of the version control Github workflow. You should be able to view a dry run of the VC process. 

### Github review process

**All changes should be reviewed via a pull request using our standard [Github](workflow.md).** Mark ADI data engineers as reviewers. A PR **must be approved** prior to merging into the master branch.

ADI data engineers' usernames: 
- hannaj06
- dkay-asics
- rknaveen17
- vishnuvarthan19

#### Timeline expectations
One a PR is opened the following timelines to have work **reviewed** can be expected:
| PR Type                              | Review SLA             | Notes                                                                 |
|--------------------------------------|------------------------|-----------------------------------------------------------------------|
| 🔁 Following Established Patterns| < 1 business day   | Granting permissions, service accounts, etc
| 🧱 Infra / New Patterns          | 3–5 business days  | These require deeper review and alignment; often more complex       |
| 🔄 Standard PR                   | 1–2 business days  |              |
| 🚨 High-priority / Blocking      | < 1 business day   | Should be prioritized and reviewed the same day      |
| 📝 Lower-priority    | 1–5 business days  | Non-blocking or minor changes may have a longer window|




Once merged into the master branch, a Slack message will be sent to the **snowsql-jobs** channel confirming whether or not each edited object was successfully deployed. 

### Production tables (asics-runkeeper)

###### New schemas

- To create a new schema in `adi_edw_db` use the following stored procedure to ensure the proper permissions propagate to `rk_analytics_engineer_rl` and `monte_carlo_role`: [**create_adi_edw_db_schema()**](https://github.com/asicsdigital/snowsql-jobs/blob/master/jobs/snowflake/asics-runkeeper/procedures/create_adi_edw_db_schema.sql).
- Tables for the analytics team are organized by content type in the `analytics` database. To ensure the proper grants get applied use the following stored procedure:[**create_analytics_schema()**](https://github.com/asicsdigital/snowsql-jobs/blob/master/jobs/snowflake/asics-runkeeper/procedures/create_analytics_schema.sql).

###### New tables

- Create production tables in the `adi_edw_db` database in a schema that matches the origin of the data.


```sql
adi_edw_db.<data_source>.<description_of_data>

adi_edw_db.bazaar_voice.reviews
```

- When creating tables, add the following columns at the beginning of the table:

```sql
etl_created_at timestamp_ntz
etl_updated_at timestamp_ntz
etl_filename varchar
```

- When inserting rows, set:

```sql
etl_created_at = current_timestamp::timestampntz
etl_updated_at = current_timestamp::timestampntz
etl_filename = metadata$filename
```

- When updating data, only set `etl_updated_at` and `etl_filename`.
- By default the `rk_analytics_engineer_rl` will have read access to all tables/views in `adi_edw_db` but explicit access needs to be granted to any non-PII roles. **Access control grants should be** **version controlled** using ['snowsql-jobs'](https://github.com/asicsdigital/snowsql-jobs/blob/master/jobs/snowflake/asics-runkeeper/grants/tableau.yaml).
- You should always document a new table with a **comment** about its usage and source, along with any other pertinent information. Do not use apostrophes. Each comment should be [version controlled](https://github.com/asicsdigital/snowsql-jobs/blob/master/jobs/snowflake/asics-runkeeper/comments/adi_edw_db.yaml).


### Personally Identifiable Information (PII)

The following types of data are considered to be personally identifiable and need to be masked if they are to be used in a dashboard:

 * email address
 * names
 * addresses
 * phone numbers
 * credit card information

To apply a masking policy, add the table(s) & column(s) to the existing [yaml file](https://github.com/asicsdigital/snowsql-jobs/blob/master/jobs/snowflake/asics-runkeeper/masking_policies/adi_edw_db.yaml) for their corresponding account & database in snowsql-jobs. Any views created on top of masked base tables will be subsequently masked. 

### Views

All view definitions should be version controlled via [snowsql-jobs](https://github.com/asicsdigital/snowsql-jobs/tree/master/jobs/snowflake/asics-runkeeper/views/adi_edw_db). Be sure to add the script according to its account, database and schema. 

- **Always** use `create or replace view` and `copy grants` when writing creation statements. 

- Be sure to exclude personally identifable information (PII) from views when granting read permission to `rk_analytics_db_read_only_nopii_rl` or a similar no-PII role.
- Explicitly grant usage and read access for `rk_periscope_rl` using [`snowsql-jobs`](https://github.com/asicsdigital/snowsql-jobs/blob/master/jobs/snowflake/asics-runkeeper/grants/tableau.yaml).
- Similar to tables, it's important to document a view via a comment. Use the same method as for tables. 

```sql
--Masking policy
database: adi_edw_db
template_file: jobs/snowflake/templates/columns_to_mask.sql.template

variables:
  - schema: bazaarvoice
    table: reviews
    columns: [author_email]
    policy: hashed_mask
```

#### Example View:
```sql
create or replace view analytics.users.reviews copy grants as(
select 
    author_email, 
    best_rating 
from adi_edw_db.bazaarvoice.reviews)
```

### Loading data

Prefer to use `copy into` over `insert into` when loading files from a stage.

#### Stages

- Use a single stage per bucket. For the asics-runkeeper account, `@adi_edw_db.public.adi_snowflake`, `@adi_edw_db.public.runkeeper_etl`, `@adi_edw_db.public.rk_etl_prod`, and `@adi_edw_db.public.runkeeper_firehose` are the most commonly used.

#### File Formats

- `json` and `csv` can be used for most cases.

- Prefer to set [format type](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table.html#format-type-options-formattypeoptions) options during `copy into` rather than creating a named format.

```sql
--Yes
file_format = (
    type = csv
    compression = brotli
    field_optionally_enclosed_by = '"'
    null_if = ''
    )

--No
file_format (format_name=csv_brotli)
```

