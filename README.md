# Dashboard Service

A Ruby on Rails social networking application featuring user authentication, microposts, and social following functionality.

## Features

- **User Authentication**: Complete user management with signup, login, and secure password handling
- **Account Management**: Email activation and password reset functionality
- **Microposts**: Users can create and share short messages with image attachments
- **Social Features**: Follow/unfollow users and view a personalized feed
- **Responsive Design**: Bootstrap-powered UI that works on all devices
- **Image Uploads**: Support for image attachments with Active Storage and AWS S3

## Tech Stack

- **Ruby**: 3.1.2
- **Rails**: 7.0.4
- **Database**: SQLite (development/test), PostgreSQL (production)
- **Frontend**: Bootstrap, Stimulus, Turbo
- **Authentication**: bcrypt
- **Image Processing**: Active Storage with AWS S3
- **Testing**: Minitest with Guard

## Prerequisites

- Ruby 3.1.2
- Bundler
- SQLite3 (for development)
- PostgreSQL (for production)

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
rails db:migrate
rails db:seed
```

4. Start the development server:
```bash
rails server
```

5. Visit `http://localhost:3000` to view the application

### Running Tests

Run the full test suite:
```bash
rails test
```

For continuous testing during development:
```bash
guard
```

## Development

### Database

The application uses SQLite3 for development and testing, and PostgreSQL for production.

To reset the database:
```bash
rails db:reset
```

To seed the database with sample data:
```bash
rails db:seed
```

### Environment Variables

For production deployment, configure the following environment variables:

- `DATABASE_URL`: PostgreSQL connection string
- `SECRET_KEY_BASE`: Rails secret key
- `AWS_ACCESS_KEY_ID`: AWS access key for S3 (if using image uploads)
- `AWS_SECRET_ACCESS_KEY`: AWS secret key for S3
- `AWS_REGION`: AWS region for S3
- `AWS_BUCKET`: S3 bucket name

## Deployment

The application is configured for deployment on Heroku or similar platforms.

### Heroku Deployment

1. Create a new Heroku app:
```bash
heroku create
```

2. Deploy the application:
```bash
git push heroku main
```

3. Run migrations:
```bash
heroku run rails db:migrate
```

4. Seed the database (optional):
```bash
heroku run rails db:seed
```

## Project Structure

```
app/
├── controllers/     # Application controllers
├── models/          # Data models (User, Micropost, Relationship)
├── views/           # View templates
├── mailers/         # Email templates and logic
├── helpers/         # View helpers
└── assets/          # Stylesheets and images

config/              # Application configuration
db/                  # Database schema and migrations
test/                # Test suite
```

## Key Models

- **User**: User accounts with authentication
- **Micropost**: Short messages/posts created by users
- **Relationship**: Follow/follower associations between users

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

See [LICENSE.md](LICENSE.md) for details.
