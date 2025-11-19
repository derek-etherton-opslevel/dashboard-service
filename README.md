# Dashboard Service

A modern web application built with Ruby on Rails that provides user management, social networking features, and content sharing capabilities.

## Features

- **User Management**
  - User registration and authentication
  - Account activation via email
  - Password reset functionality
  - User profile management with image uploads

- **Social Features**
  - User-to-user following/followers system
  - Activity feed showing posts from followed users
  - User discovery and social connections

- **Content Management**
  - Microposts (short messages up to 140 characters)
  - Image attachments with automatic resizing
  - Paginated content views

- **Security**
  - Secure password encryption with BCrypt
  - Session management with remember me functionality
  - Protection against session hijacking
  - Time-limited password reset tokens

## Tech Stack

- **Ruby** 3.1.2
- **Rails** 7.0.4
- **Database**: SQLite (development/test), PostgreSQL (production)
- **Frontend**: Bootstrap, Stimulus.js, Turbo
- **Image Processing**: Active Storage with AWS S3 support
- **Authentication**: BCrypt
- **Pagination**: will_paginate

## Prerequisites

- Ruby 3.1.2
- Bundler
- SQLite3 (development)
- PostgreSQL (production)
- ImageMagick (for image processing)

## Getting Started

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd dashboard-service
```

2. Install dependencies:
```bash
bundle install
```

3. Set up the database:
```bash
rails db:create
rails db:migrate
```

4. (Optional) Seed the database with sample data:
```bash
rails db:seed
```

### Running the Application

Start the Rails server:
```bash
rails server
```

The application will be available at `http://localhost:3000`

### Running Tests

Execute the test suite:
```bash
rails test
```

For continuous testing during development:
```bash
guard
```

## Configuration

### Environment Variables

The following environment variables should be configured for production:

- `DATABASE_URL` - PostgreSQL database connection string
- `SECRET_KEY_BASE` - Rails secret key for session encryption
- `AWS_ACCESS_KEY_ID` - AWS access key for S3 storage
- `AWS_SECRET_ACCESS_KEY` - AWS secret key for S3 storage
- `AWS_REGION` - AWS region for S3 bucket
- `AWS_BUCKET` - S3 bucket name for file storage

### Email Configuration

Configure email settings in `config/environments/production.rb` for:
- Account activation emails
- Password reset emails

## Deployment

### Production Setup

1. Set up a PostgreSQL database
2. Configure environment variables
3. Set up AWS S3 bucket for file storage
4. Run migrations:
```bash
rails db:migrate RAILS_ENV=production
```

5. Precompile assets:
```bash
rails assets:precompile RAILS_ENV=production
```

### Heroku Deployment

```bash
heroku create your-app-name
git push heroku main
heroku run rails db:migrate
heroku run rails db:seed  # Optional
```

## Development

### Code Quality

- Follow Ruby style guide
- Write tests for new features
- Ensure all tests pass before committing

### Database Management

Reset database:
```bash
rails db:reset
```

Rollback migration:
```bash
rails db:rollback
```

## Project Structure

```
app/
├── controllers/     # Application controllers
├── models/         # Data models
├── views/          # View templates
├── helpers/        # View helpers
├── mailers/        # Email mailers
└── assets/         # CSS, JavaScript, images

config/
├── environments/   # Environment-specific configs
├── initializers/   # Initialization scripts
└── routes.rb       # Application routes

db/
├── migrate/        # Database migrations
└── seeds.rb        # Seed data

test/               # Test suite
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

For issues and questions, please open an issue in the repository.
