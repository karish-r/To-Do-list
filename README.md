TaskFlow
A full-stack, responsive To-Do List & Task Management web application built with React, TypeScript, Tailwind CSS, Lucide React, and Supabase (PostgreSQL + Authentication + Row Level Security).

Features
1.Supabase Authentication: Email/password registration, login, logout, persistent sessions, forgot password email flow, and password reset recovery.
2.PostgreSQL Task CRUD: Create, read, update, delete, and toggle completion status (Pending / Completed) directly against your Supabase tasks table.
3.Row Level Security (RLS): Every database query is strictly scoped to the authenticated user via auth.uid() = user_id.
4.Dashboard & Live Statistics: Real-time counts for Total Tasks, Completed Tasks, Pending Tasks, and Overdue Tasks.
5.Search, Filter, Sort & Pagination: Search by title, filter by status (All, Pending, Completed) and priority (High, Medium, Low), sort by creation date or due date, highlight overdue tasks, and paginate large task lists.
