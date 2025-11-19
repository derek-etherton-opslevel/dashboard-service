# Dashboard Service

A modern Ruby on Rails web application providing a social dashboard platform with user management, content sharing, and social networking features.

## Features

- **User Authentication & Authorization**
  - Secure user registration and login with bcrypt password encryption
  - Email-based account activation
  - Password reset functionality
  - Remember me functionality for persistent sessions
  - Admin user capabilities

- **Social Features**
  - Create and share microposts with image attachments
  - Follow and unfollow users
  - View personalized feed with posts from followed users
  - User profile pages with follower/following counts

- **Content Management**
  - Post creation and deletion
  - Image upload support with Active Storage
  - Paginated feeds and user lists
  - Real-time content updates

## Tech Stack

- **Framework:** Ruby on Rails 7.0.4
- **Ruby Version:** 3.1.2
- **Database:** 
  - SQLite3 (development/test)
  - PostgreSQL (production)
- **Frontend:** 
  - Bootstrap 3.4.1 with Sass
  - Stimulus JS
  - Turbo Rails
  - Importmap for JavaScript
- **Storage:** AWS S3 (production)
- **Authentication:** bcrypt
- **Testing:** Minitest with Capybara and Selenium

## Prerequisites

- Ruby 3.1.2
- Bundler
- SQLite3 (for development)
- PostgreSQL (for production)
- Node.js (for JavaScript dependencies)

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd dashboard-service
```

### 2. Install dependencies

```bash
# Install Ruby gems
bundle install

# Skip production gems in development
bundle config set --local without 'production'
bundle install
```

### 3. Database setup

```bash
# Create and migrate the database
rails db:create
rails db:migrate

# Seed with sample data (optional)
rails db:seed
```

### 4. Run the application

```bash
# Start the Rails server
rails server
```

Visit `http://localhost:3000` in your browser.

### 5. Run tests

```bash
# Run the full test suite
rails test

# Run specific test files
rails test test/models/user_test.rb
```

## Development

### Running with Guard

For continuous testing during development:

```bash
bundle exec guard
```

### Database Reset

If you need to reset your database:

```bash
rails db:reset
```

This will drop, create, migrate, and seed the database.

## Deployment

### Production Environment

The application is configured to run on Heroku with the following production services:

- PostgreSQL database
- AWS S3 for file storage
- SendGrid for email delivery (optional)

### Deploy to Heroku

```bash
# Create Heroku app
heroku create your-app-name

# Add PostgreSQL
heroku addons:create heroku-postgresql:hobby-dev

# Deploy
git push heroku main

# Run migrations
heroku run rails db:migrate

# Seed the database (optional)
heroku run rails db:seed
```

### Environment Variables

Set the following environment variables in production:

```bash
# AWS S3 Configuration (for file uploads)
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=your_region
AWS_BUCKET=your_bucket_name

# SendGrid (for email)
SENDGRID_USERNAME=your_username
SENDGRID_PASSWORD=your_password
```

## Project Structure

```
dashboard-service/
├── app/
│   ├── controllers/      # Request handlers
│   ├── models/           # Data models (User, Micropost, Relationship)
│   ├── views/            # HTML templates
│   ├── helpers/          # View helpers
│   ├── mailers/          # Email templates and logic
│   └── assets/           # CSS, JavaScript, images
├── config/               # Application configuration
├── db/                   # Database migrations and schema
├── test/                 # Test suite
└── public/               # Static files
```

## API Endpoints

The application provides the following main routes:

- `GET /` - Home page with feed
- `GET /signup` - User registration
- `GET /login` - User login
- `GET /users/:id` - User profile
- `GET /users/:id/following` - Users being followed
- `GET /users/:id/followers` - User's followers
- `POST /microposts` - Create a new post
- `DELETE /microposts/:id` - Delete a post
- `POST /relationships` - Follow a user
- `DELETE /relationships/:id` - Unfollow a user

## Testing

The application includes comprehensive test coverage:

```bash
# Run all tests
rails test

# Run with detailed output
rails test -v

# Run specific test suites
rails test:models
rails test:controllers
rails test:integration
rails test:system
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

See [LICENSE.md](LICENSE.md) for details.

## Support

For issues, questions, or contributions, please open an issue in the repository.
