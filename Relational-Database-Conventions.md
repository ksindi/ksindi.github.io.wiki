# Relational Database Conventions

Fork from Silicon Age Relational Database Conventions (v1.1 2000-AUG-30)

Original authors:  
R. Robert Hentzel
([topquark@silicon-age.com](<topquark@silicon-age.com>))  
Tim Hentzel
([thentzel@silicon-age.com](<thentzel@silicon-age.com>))

[Sections](#Sections):

-   [Tables](#Tables)
-   [Fields](#Fields)
-   [Identities (Surrogate Keys)](#Identities)
-   [Integrity](#Integrity)
-   [Other Database Objects](#Other-Database-Objects)
-   [Tracking](#Tracking)
-   [Normalization](#Normalization)
-   [Design Best Practices](#Design)
-   [Miscellaneous](#Misc)
-   [Documentation](#Documentation)

[Appendices](#Appendices):
-   [Appendix A: Common Abbreviations](#Common-Abbreviations)
-   [Appendix R: Reserved Words](#Reserved-Words)
-   [Appendix S: Recommended Data Modeling Software](#Recommended-Data-Modeling-Software)
-   [Appendix T: Sample Triggers](#Sample-Triggers)

### Sections

#### Tables

-   Table names will be singular nouns.
-   The initial character of each table name and the first character of
    each *significant* word in a table name should be uppercase. All
    other characters should be lowercase.
-   Separate words in table names will be separated by underscores.
-   Table names will be restricted to 30 characters for portability
    reasons.
-   Words reserved by common databases (Oracle, Informix, Sybase, SQL
    Server) may not be used as table names.
-   Words may not be abbreviated unless the abbreviation is clear,
    documented, and is used consistently within the data model.
-   If a table Y provides the principal classification of the rows of
    another table X and, in addition, is both slowly-changing and
    single-level, it should be named "X\_Type".
-   Table names may not be generic collective words like "Group" or
    "Set".
-   Self-referencing, hierarchical tables should have the morpheme
    "\_Tree" appended to their names. The "\_Tree" morpheme should *not*
    be included in the name of the primary key because the values
    contained therein do not have a tree structure. Likewise,
    association tables joining a self-referencing table should not
    include the "\_Tree" in their name.
-   Tables implementing many-to-many relationships should be given names
    like "X\_to\_Y" where X and Y are the names of the other tables. The
    tables represented by X and Y should be included in the name in
    alphabetical order, i.e. Exercise_to_Member, not
    Member\_to\_Exercise. The "to" is not capitalized in the name of a
    table. Whenever possible, eschew table names of the form "X\_to\_Y",
    replacing them with precise names for the relationship.
-   Table names of the form X\_to\_Y\_to\_Z are not allowed; at least
    one of the subrelationships (X\_to\_Y or X\_to\_Z) should be
    renamed.

    **Table naming examples:**  

    | Example       | Rating | Reason                                             |
    |---------------|--------|----------------------------------------------------|
    | Level         | Bad:   | “Level” is a reserved word in SQL Server           |
    | dexter        | Bad:   | First letters should be capitalized                |
    | Zip\_Codes    | Bad:   | Plural and “ZIP” should be capitalized             |
    | Receipt       | Good.  |                                                    |
    | StarWars      | Bad:   | Words should be separated by underscores           |
    | Criteria      | Bad:   | “Criteria” is plural; should be “Criterion”        |
    | Thrashed      | Bad:   | Not a noun                                         |
    | Turkey\_Pie   | Good.  |                                                    |
    | Age\_of\_Emps | Bad:   | “of” should be capitalized and “Emps” is not clear |


#### Fields

-   Field names will be singular nouns or verb phrases.
-   Field names will be entirely lowercase.
-   Separate words in field names will be divided by underscores.
-   Field names will be restricted to 30 characters for portability
    reasons.
-   The names of fields intended for frequent use as the target of
    foreign keys will have their table name prepended, if a table name
    has not already been prepended.
-   Words reserved by common databases (Oracle, Informix, Sybase, SQL
    Server) may not be used as field names.
-   Words may not be abbreviated unless the abbreviation is clear and is
    used consistently within the data model (See [Appendix C](#ABBREVIATIONS)).
-   Surrogate keys will be named "id", probably with the table name
    prepended.
-   A field which contains numbers indicated the order in which its
    elements should be displayed or processed should be called "seq"
    ("seq" instead of "sequence" to prevent naming conflicts with Oracle
    sequences). If multiple sequences are necessary, a role descriptor
    should be prepended to "seq" as in "display\_seq".
-   Most tables should contain textual fields called "description" and
    "note". The desc field should contain information that could be
    displayed to a user or client detailing the row. The note field
    should contain internal information of interest to data entry
    operators or system administrators.
-   The field name "name" is suggested for names that will be meaningful
    for frequent external users of the system ("Serial Port 25M").
    "long\_name" is suggested for names that beginners will need
    ("Serial Port, RS232C, 25-pin, male"). "short\_name" is suggested
    for names that can be used for experts ("RS232C-25m") in order to
    save room. Not all of these three fields need always be present,
    though if long\_name or short\_name is present, name should also be.
-   Tables with data that will need to be statically bound to by
    developers should contain a "code" column. This column should
    contain only capital letters, underscores and no whitespace
    characters. This column should be uniquely indexed. Consider, for
    example, the following table:\
    ```sql
        CREATE TABLE Department (
            department_id NUMERIC(10,0) PRIMARY KEY,
            code VARCHAR2(50) NOT NULL UNIQUE CHECK( (UPPER(code) = code) AND ( INSTR(code, ' ') = 0) ),
            name VARCHAR2(100) NOT NULL UNIQUE
        );
    ```

    Typical entries in the name field would include "Finance", "Human
    Resources", and "Engineering". Related code entries would include
    "FINANCE", "HUMAN\_RESOURCES", and "ENGINEERING."

-   Note that by default the ER/win modeling tool does not allow fields
    to have the same name even if they are in different tables. To
    implement this standard correctly, change the appropriate model
    property to "duplicate names allowed."

#### Identities

-   Surrogate keys will have an integral data type whose size is
    approximately 32 bits (INT for SQL Server, NUMBER(9,0) for Oracle).
-   Identities will start at 1000 and increment by one (except for the
    special values described in III.3 and III.4).
-   Surrogate keys will always have the following eight special
    one-digit codes used to encode various common types of missing data:

    | Identifier | Meaning                |
    |------------|------------------------|
    | 1          | None                   |
    | 2          | Not Applicable         |
    | 3          | Unspecified            |
    | 4          | Unknown                |
    | 5          | Custom                 |
    | 6          | Structural or Internal |
    | 7          | Error                  |
    | 8          | Inherit                |

-   To illustrate the use of these values, suppose that there are two
    tables, Person and Hat and that Person.hat\_id is a foreign key to
    Hat.hat\_id.

    -   If Person.hat\_id = 1 it means that the person currently has no
        hat (and we know it) but that there is no reason that (s)he
        couldn't wear one without invalidating other information in the
        Person record.
    -   If Person.hat\_id = 2 it means that because of some other
        information in the Person record, it is logically inconsistent
        for that Person to be associated with a hat. Changing the
        hat\_id to a valid record would necessarily involve altering
        some other data that indicates whether or not that record can be
        associated with a hat. For instance, if Person.cremated is true,
        Person.hat\_id may be set to 2.
    -   If Person.hat\_id = 3 it means that the person may be associated
        with a hat or may not be, but the current state is not known.
        This is the usual state for fields of newly-inserted records. In
        general, users should be promptly to complete "Unspecified"
        fields when doing data entry.
    -   If Person.hat\_id = 4 is similar to 3, but denotes the situation
        in which extensive efforts have been expended to discover the
        true state, but they have failed. Users should, in general, not
        be prompted to complete "Unknown" fields since it is assumed
        that discovering the proper information will be costly.
    -   If Person.hat\_id = 5 it means that the Person is associated
        with an object that cannot be properly represented by the Hat
        table but which is felt, logically, to share some
        characteristics of a hat. These records are difficult to process
        automatically since the functionality required can not, by
        definition, be expressed within the data model. Processing is
        highly model-dependent but might involve, for instance,
        generating output for all records with "Custom" identifiers and
        sending them to human operators while all normal records and
        processed, printed, and mailed separately. The Person.note field
        can be used to describe the custom actions that are to be taken.
        Extensive use of "Custom" should be taken as an indictment of
        the data model.
    -   If Person.hat\_id = 6 it means that it represents a value
        required for these special values by referential integrity, but
        which is meaningless. For instance, if Hat.color\_type\_id
        refers to Color\_Type.color\_type\_id then Hat.color\_type\_id
        should be 6 for Hat.hat\_id BETWEEN 1 and 8.
    -   If Person.hat\_id = 7 it means that some sort of error has
        occurred in the generation of the identifier. Like 5, this
        should be rarely used.
    -   If Person.hat\_id = 8 it means that, so far as applications are
        concerned, the value of the field should be obtained from some
        other part of the data model. For instance, if
        Person.occupation\_id refers to Occupation.occupation\_id which
        has a default hat stored in Occupation.hat\_id, then a value of
        8 in Person.hat\_id indicates that the actual hat\_id for that
        Person should be obtained from
        Occupation[Person.occupation\_id].hat\_id. There is no standard
        way of encoding the field or constant that should be used when
        an 8 is encountered in the data; this is highly model-dependent.

-   Some tables may require additional special codes, most frequently
    for different types of inheritance. They should be given 2- or
    3-digit codes as appropriate.

#### Integrity

All tables will have primary keys.

All logical foreign key relationships will be created; if performance
considerations prevent their use, they should be disabled, not deleted.

Nearly every table should have a surrogate key which forms its (entire)
primary key.

NULLs should appear only when a field is inapplicable to the row because
of polymorphism. In some databases NULL may also be used to indicate the
empty string if it is syntactically identical to ''. In addition, some
databases treat NULL textual fields far more (space-)efficiently than
empty textual fields; in these cases the use of NULL may be preferable.
In all other cases, NULL values should not appear and fields should be
declared "NOT NULL."

The status of unavailable data should be indicated using the following
convention:

-   For foreign keys to surrogate keys (that is, id fields), the
    standard single-digit codes should be used (see III) along with any
    specific two- or three-digit codes defined only for that table (see
    [Special Codes](#Special-Codes)).
-   For character data, the following characters, codes, or strings
    should be used to indicate the status of the field. These obviously
    encode special cases which should be checked by applications in
    order to perform the correct action.

    | Meaning     | 1-2 Chars | 3-14 Chars | 15+ Chars        |
    |-------------|-----------|------------|------------------|
    | None        | ‘-’       | ‘—’        | ‘None’           |
    | Not App.    | ‘/’       | ‘///’      | ‘Not Applicable’ |
    | Unspecified | ‘?’       | ‘???’      | ‘Unspecified’    |
    | Unknown     | ‘&’       | ‘&&&’      | ‘Unknown’        |
    | Custom      | ‘~’       | ‘~~~’      | ‘Custom’         |
    | Structural  | ‘\#’      | ‘\#\#\#’   | ‘Structural’     |
    | Error       | ‘!’       | ‘!!!’      | ‘Error’          |
    | Inherit     | ‘^’       | ‘^^^’      | ‘Inherit’        |

    *An attempt has been made to choose codes that will not interfere
    with real data. In the event that they do, choose appropriate codes
    and document the deviation from the standard.*

Where appropriate, character fields should DEFAULT to the appropriate
value which, in most cases, will be '?', '???', or 'Unspecified'.

All foreign keys should be NOT NULL.

### Other Database Objects

-   Views should follow the naming conventions for tables except that
    the morpheme "\_v" should be appended to the name (without altering
    field names in any way).
-   Indexes
    -   Primary Key indexes should be named XPK\_[Table]. The X
        indicates an index and PK signifies a primary key.
    -   Foreign Key indexes should be named XFK[sequence the index was
        created]\_[Table].
    -   Unique Keys should be named XAK[sequence the index was
        created]\_[Table]. The AK stands for alternate key.
    -   Other indexes should be name X[sequence the index was
        created]\_[Table]
-   Triggers should be named [Table]\_tr\_[Action][Timing], where
    [Action] is some combination of "i", "u", "d", and "s" indicating
    insert, update, delete, and select respectively. If the database
    allows the specification of BEFORE and AFTER triggers (as Oracle
    does), the Timing variable should be replaced with "b" or "a".
-   Sequences (in Oracle) should be named after the field that it will
    be used to populate and have "\_sq" appended to its name.
-   Named defaults (as in SQL Server and Sybase) should have "\_df"
    appended to their names.
-   Denormalized tables that are automatically maintained by triggers,
    background processes, or other means should have "\_d" appended to
    their names.
-   User defined types should have "\_t" appended to their names.
-   Stored procedures should have "\_sp" appended to their names.

#### Tracking

-   All tables should have fields named "inserted" and "updated" that
    contain the times at which each row was inserted and last updated.
    The appropriate datatypes are DATETIME in SQL Server and DATE in
    Oracle. These fields should be NOT NULL and default to the current
    date and time (getdate() in SQL Server, SYSDATE in Oracle).
-   Whenever performance considerations allow, the inserted and updated
    fields should be maintained by triggers. See Appendix T for examples
    of such triggers for Oracle and SQL Server.
-   Columns used to indicate the first and last dates (or other ranges)
    of validity for a row should be named "start\_valid" and
    "end\_valid" respectively. "9999-01-01" should be used as the
    general code for a row that is currently valid and has no specified
    date of invalidation.

#### Normalization

-   All data models should be in Boyce-Codd Normal Form; BCNF is
    slightly stronger than Third Normal Form and, in most cases, is
    equivalent to it.
-   Denormalization from this standard should be documented and
    justified.
-   BCNF is described at
    [http://www.cs.jcu.edu.au/ftp/web/teaching/Subjects/cp3020/6/6.html]
    (http://www.cs.jcu.edu.au/ftp/web/teaching/Subjects/cp3020/6/6.html)
    along with First, Second, and Third Normal Forms for reference.

#### Design Best Practices

-   Measurements
    -   When storing measurement information such as mass, length,
        volume, time, etc. choose one unit of measurement that will be
        used throughout the database and separately store the display
        method preferred by the user and a list of conversions from the
        base unit.
    -   Recommended standards of measurement are kilograms, meters,
        cubic meters, and the number of milliseconds since January 1,
        1970 for time/date fields (epoch time).
-   Self-Referencing Tables
    -   The column that references the primary-key of the table will
        generally be called parent\_[name of the id column]. For
        example, if the table was named Turkey\_Pie, the primary key
        would be turkey\_pie\_id and the column referencing
        turkey\_pie\_id would be parent\_turkey\_pie\_id.
    -   The parent id of top-level entries should have their parent\_id
        set to the primary key.

#### Miscellaneous

-   True is to be represented as +1, false as 0. In particular, note
    that Visual Basic takes true to be -1.
-   If (positive integer)-valued fields (that are not identifiers) need
    to indicate various types of missing information, use the negated
    single-digit codes for the ids (-3 is Unspecified, for example). If
    integer-valued fields need this capability, implement and document a
    model-specific system for doing so.
-   In all cases, minimize the use of NULL.
-   Whenever possible place SQL commands in stored procedures and call
    the procedures from applications.
-   Usefully comment all SQL commands in applications that use
    non-standard database extensions.
-   All model diagrams should include the Silicon Age, Inc. name (and
    logo, if possible), the Silicon Age URL, the creator['s|s'] names
    and e-mail addresses, the date started, the name of the client, the
    date completed, the version number, and the location of complete
    documentation.
-   All data models should contain a table created as:
    ```sql
        CREATE TABLE Model_Version(
                model VARCHAR(64) NOT NULL,
                version VARCHAR(64) NOT NULL,
                PRIMARY KEY (model)
        )
    ```

    which is kept up-to-date with the current version number. This will
    allow application programs to check that they have connected to a
    model which will support the structures they with which they are
    familiar.

-   In no case should entity names ever include spaces. Unless
    absolutely necessary, table names should contain only alphanumeric
    characters and underscores.

#### Documentation

-   Not Available.

### Appendices

-   Appendix R: Common Abbreviations/Acronyms
    -   The following are common abbreviations that are commonly used by
        Silicon Age in production databases. Document the use of any
        abbreviation when used for naming database objects no matter how
        common the usage.

        | Abbreviation/Acronym | Expansion    |
        |----------------------|--------------|
        | cls                  | class        |
        | def                  | defintion    |
        | disp                 | display      |
        | org                  | organization |
        | qty                  | quantity     |
        | seq                  | sequence     |
        | std                  | standard     |
        | str                  | string       |
        | sys                  | system       |
        | val                  | value        |
         
    -   Any standard measurement reductions such as "mi" for mile and
        "km" for kilometer.

-   Appendix R: Reserved Words
    -   Not Available

-   Appendix T: Sample Triggers
    -   Not Available
