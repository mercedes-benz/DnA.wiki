As part of Storage bucket service it is possible to automatically share data with other users if they are stored in Parquet format in the Storage bucket.
When one Parquet file is selected - file menue offers "Publish to Trino" feature:

![image](https://github.com/mercedes-benz/DnA/assets/46560523/3a99b587-79f6-4585-8cc3-2031a34c125e)

In case of sharing user needs to define Schema and Table name:

![image](https://github.com/mercedes-benz/DnA/assets/46560523/22e33aa2-a5c0-4a25-bf77-cf765a6692f2)

With confirming this action, DnA Platform will register Parquet file as external table in Trino.
Users can then consume this data over Trino SQL layer.
In the future we will enable grants (read and write) for this, for now Trino SQL is available for every registered user.