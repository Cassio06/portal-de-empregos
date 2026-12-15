# Academic Job Portal in C

## Overview

An academic job portal built in **C** to connect **employers**, **students**, and **alumni** at an institution.

The system supports registration and sign-in, job postings, applications, candidate selection, and administration. It uses `.txt` files as a simple data store.

## Project goals

- Give employers a way to post openings, review applicants, and select candidates.
- Let students and alumni browse openings and apply.
- Give administrators tools to manage users, employers, postings, and reports.

## User roles

### Employer

- Register and sign in.
- Create, edit, delete, or deactivate job postings.
- Review applicants and select candidates.

### Student or alumnus

- Register and sign in.
- Browse available jobs and filter by field.
- Apply for openings and see which applications were selected.

### Administrator

- Sign in and create additional administrators.
- List users, employers, and job postings.
- Remove users and remove or deactivate job postings.
- Generate a system-wide report.

> Default administrator account for the local academic demo:
>
> Email: `admin`  
> Password: `admin123`

## Registration

### Employer

- Email address
- Password
- Field of work

### Student or alumnus

- Email address
- Password
- Field of interest
- Academic status (current student or alumnus)
- Current semester for students

## Job postings

A posting includes:

- Automatically assigned ID
- Title and field
- Description and requirements
- Employer's email address
- Total and filled openings
- Status (active or inactive/closed)

## Browsing and searching

Students can list active postings or search by field. Employers and administrators can also view the registered postings.

## Applications

1. The applicant browses available postings and chooses one by ID.
2. The system records the application.
3. The employer reviews applications and can select candidates.
4. The system closes the posting automatically when all openings are filled.

Student and alumni accounts can apply once per active posting. Only employers can select candidates.

## Administration

Administrators can create more administrator accounts, list users and employers, remove users, and remove or deactivate postings. The system-wide report includes:

- Total users, with counts for administrators, employers, students, and alumni
- Active and inactive postings
- Submitted, selected, and rejected applications

## Data storage

The system stores data in three `.txt` files:

- `usuarios.txt`
- `vagas.txt`
- `candidaturas.txt`

Records use `|` as a field separator and are written and read with `fprintf` and `fscanf`.

## Business rules

- Only employers can create, edit, or remove postings.
- Only students and alumni can apply.
- Only administrators can access the administration menu.
- Email addresses must be unique and pass basic format validation.
- Required fields cannot be empty, and overly long input is rejected.
- A posting closes when all openings are filled. Any applications still pending are marked as “Não Selecionado” (Not Selected).

## System structure

- Main menu and registration and sign-in menu
- Menus for employers, students, and administrators
- Modules for users, postings, applications, and tests
- Utilities for validation, safe input, clearing the screen, and showing a loading bar

## Technologies

- C and `struct`
- File I/O with `fopen`, `fprintf`, `fscanf`, and `fclose`
- String and input handling with `strcmp`, `strcpy`, and `fgets`
- Interactive terminal menus and input validation
- Basic Windows and Linux compatibility

## Built-in tests

The main menu includes a basic test suite. It checks that valid email addresses are accepted, addresses missing `@` or a dot are rejected, and lookups handle missing postings and applications.

## Build and run

Compile the program:

```bash
gcc trabalho.c -o trabalho
```

On Linux, run:

```bash
./trabalho
```

On Windows, launch:

```bash
trabalho.exe
```

## Contributors

- [Cássio Filipe Meireles de Carvalho Braga](https://github.com/Cassio06)
- [Charlys Arthur Daher de Medeiros Salmento](https://github.com/Charlys7)
- [Gabriel de Assis Buhatem](https://github.com/GabrieldeAssisBuhatem)
- [Cezar Gabriel de Souza Vicente Mendes](https://github.com/gavriEl07)
- [Lukas Souza Melo](https://github.com/rdzzz-cmd)

## License

This academic project is available for study, testing, and improvement.
