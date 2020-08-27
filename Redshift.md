# CREATE TABLE
```
CREATE TABLE analysis.i18n_string_tracking_events (
created_at timestamp,
url varchar(2000),
string_key varchar(200),
environment varchar(128),
);
```

# ADD COLUMN
```
ALTER TABLE analysis.i18n_string_tracking_events
ADD source varchar(100);
```

# ALTER COLUMN
```
ALTER TABLE analysis.i18n_string_tracking_events
ALTER COLUMN string_key TYPE varchar(400);
```

# STL_LOAD_ERRORS
```
select top 100 * from stl_load_errors order by starttime desc
```