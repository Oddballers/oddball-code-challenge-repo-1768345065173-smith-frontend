# oddball-code-challenge-repo-1768345065173-smith-frontend

# Coding Challenge

## Problem Description
John, this coding challenge is designed for a Frontend position at an intermediate level. Your task is to build a simple React application that displays a list of users and allows for the addition of new users.

## Requirements
- Create a React application that displays a list of users.
- Users can be added through a form.
- Each user should have a name and an email address.
- The application should validate the input fields and display error messages if the input is invalid.
- The list should automatically update when a new user is added.

## Technical Specifications  
- Use React (version 16.8 or higher).
- Use functional components and hooks (useState, useEffect).
- The application should be styled using CSS.
- Ensure that the application is responsive.

## Starter Files

### File 1: App.js
```javascript
import React, { useState } from 'react';
import UserList from './UserList';
import './App.css';

const App = () => {
    const [users, setUsers] = useState([]);
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [error, setError] = useState('');

    const addUser = (event) => {
        event.preventDefault();
        if (name === '' || email === '') {
            setError('Both fields are required');
            return;
        }
        setUsers([...users, { name, email }]);
        setName('');
        setEmail('');
        setError('');
    };

    return (
        <div className="App">
            <h1>User List</h1>
            <form onSubmit={addUser}>
                <input
                    type="text"
                    value={name}
                    onChange={(e) => setName(e.target.value)}
                    placeholder="Name"
                />
                <input
                    type="email"
                    value={email}
                    onChange={(e) => setEmail(e.target.value)}
                    placeholder="Email"
                />
                <button type="submit">Add User</button>
            </form>
            {error && <p className="error">{error}</p>}
            <UserList users={users} />
        </div>
    );
};

export default App;
```

### File 2: UserList.js  
```javascript
import React from 'react';

const UserList = ({ users }) => {
    return (
        <ul>
            {users.map((user, index) => (
                <li key={index}>
                    {user.name} - {user.email}
                </li>
            ))}
        </ul>
    );
};

export default UserList;
```

### File 3: App.css  
```css
.App {
    text-align: center;
    margin: 20px;
}

input {
    margin: 5px;
    padding: 10px;
}

button {
    padding: 10px 15px;
}

.error {
    color: red;
    font-weight: bold;
}
```

## Sample Data (if applicable)
No sample data is provided as users will be added through the form.

## Evaluation Criteria
- Correctness: The application should function as specified.
- Code Quality: The code should be clean, well-organized, and follow best practices.
- User Experience: The application should be easy to use and visually appealing.

## Submission Instructions
Please submit your project as a zipped folder containing all files. Ensure that you include a README file with instructions on how to run the application. The submission should be in .zip format.