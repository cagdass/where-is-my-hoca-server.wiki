# Welcome to the Where is my Hoca? Server wiki!

## Here is thine API

###  Professors

**Find all professors:**

```GET /professors```

**Find classes given by a professor:**

```GET /professors/professor?name=[professor name]```

Example:

```GET /professors/professor?name=David Davenport```

### Departments

**Find all departments:**

```GET /deparments```

**Find courses given by a department:**

```GET /departments/department?departmentCode=[department code]```

Example:

```GET /departments/department?departmentCode=CS```

### Buildings

**Find all buildings:** (*Yeah I know why not /buildings*), should actually be /buildings

```GET /building```

**Find classrooms at a building:**

```GET /buildings/building?building=[building name]```

Example:

```GET /buildings/building?building=EB```

### Classrooms

**Find all classrooms:**

```GET /classrooms```

**Find classes taught at a classroom:**

```GET /classrooms/classroom?classroom=[classroom name]```

Example:

```GET /classrooms/classroom/?classroom=B-Z08```