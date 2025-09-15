# oddball-code-challenge-repo-1757937271938-test-frontend-developer

# Coding Challenge

## Problem Description
Hi Alex, this coding challenge is for the Frontend Developer position. You will build a simple web application using React and TypeScript that displays a list of users with their details.

## Requirements
1. Create a React component that fetches a list of users from a provided API endpoint.
2. Display the list of users in a styled component.
3. Each user should display their name, email, and a button that, when clicked, shows additional details.
4. Implement unit tests for your components using Jest.
5. Ensure the application is responsive and visually appealing.

## Technical Specifications  
- Use React (with hooks) and TypeScript.
- Use CSS for styling (you can use SCSS if preferred).
- The application should handle loading states and errors gracefully.
- You have 90 minutes to complete the challenge.

## Starter Files

### File 1: `UserList.tsx`
```typescript
import React, { useEffect, useState } from 'react';
import UserDetail from './UserDetail';
import './UserList.css';

interface User {
    id: number;
    name: string;
    email: string;
}

const UserList: React.FC = () => {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState<boolean>(true);
    const [error, setError] = useState<string | null>(null);
    const [selectedUser, setSelectedUser] = useState<User | null>(null);

    useEffect(() => {
        fetch('https://jsonplaceholder.typicode.com/users')
            .then(response => {
                if (!response.ok) {
                    throw new Error('Network response was not ok');
                }
                return response.json();
            })
            .then(data => {
                setUsers(data);
                setLoading(false);
            })
            .catch(err => {
                setError(err.message);
                setLoading(false);
            });
    }, []);

    const handleUserClick = (user: User) => {
        setSelectedUser(user);
    };

    if (loading) return <div>Loading...</div>;
    if (error) return <div>Error: {error}</div>;

    return (
        <div className="user-list">
            {users.map(user => (
                <div key={user.id} className="user-item" onClick={() => handleUserClick(user)}>
                    <h2>{user.name}</h2>
                    <p>{user.email}</p>
                    <button>Show Details</button>
                </div>
            ))}
            {selectedUser && <UserDetail user={selectedUser} />}
        </div>
    );
};

export default UserList;
```

### File 2: `UserDetail.tsx`  
```typescript
import React from 'react';

interface User {
    id: number;
    name: string;
    email: string;
}

interface UserDetailProps {
    user: User;
}

const UserDetail: React.FC<UserDetailProps> = ({ user }) => {
    return (
        <div className="user-detail">
            <h2>Details for {user.name}</h2>
            <p>Email: {user.email}</p>
            <p>ID: {user.id}</p>
        </div>
    );
};

export default UserDetail;
```

### File 3: `UserList.css`
```css
.user-list {
    display: flex;
    flex-direction: column;
    padding: 20px;
}

.user-item {
    border: 1px solid #ccc;
    padding: 10px;
    margin-bottom: 10px;
    cursor: pointer;
}

.user-item:hover {
    background-color: #f0f0f0;
}

.user-detail {
    margin-top: 20px;
    border: 1px solid #000;
    padding: 15px;
}
```

## Sample Data
You can use the user data from the JSONPlaceholder API at `https://jsonplaceholder.typicode.com/users`.

## Evaluation Criteria
- Correctness of the implemented functionality.
- Code quality and organization.
- Proper usage of React and TypeScript features.
- Responsiveness and UI/UX considerations.
- Quality of tests written.

## Submission Instructions
Please submit your code as a zip file containing the following:
- All modified files (UserList.tsx, UserDetail.tsx, UserList.css).
- Any additional files required for tests (e.g., test files).
- Ensure your code is well-commented and easy to understand.

Good luck, Alex!