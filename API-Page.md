# API Reference

### Render the poll form

```http
  GET /abiabstimmung/
```

### Get all students

```http
  GET /abiabstimmung/studentmanagement/
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `api_key` | `string` | **Required**. Your API key |

### Get all students

```http
  GET /abiabstimmung/studentmanagement/deletestudent/${id}
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `id` | `int` | **Required**. student ID |
