# Enterprise Payment Processing System

## 🌐 Overview
A comprehensive **containerized payment infrastructure** replicating industry-leading payment gateway functionalities. Built with **Node.js, Express, PostgreSQL**, and **Docker**, this system provides end-to-end payment solutions including merchant management, multi-method payments, and secure checkout experiences.

## 📋 System Architecture

### 🏗️ Core Components
- **Merchant Management Platform** - Registration, authentication, and API credential management
- **Payment Processing Engine** - Multi-method payment handling with transaction lifecycle management
- **Hosted Checkout Interface** - Customer-facing payment collection interface
- **Analytics Dashboard** - Merchant transaction monitoring and insights

### 🔄 Payment Flow
```
Order Creation → Checkout Initialization → Payment Method Selection → 
Transaction Processing → Status Verification → Completion Notification
```

## 🛠️ Technical Implementation

### Backend Services
| Service | Port | Purpose |
|---------|------|---------|
| API Gateway | 8000 | Primary REST API endpoint |
| Merchant Dashboard | 3000 | Business-facing analytics UI |
| Checkout Interface | 3001 | Customer payment collection |
| PostgreSQL | 5432 | Persistent data storage |

### Database Schema
- **Merchants** - Business account information
- **Orders** - Payment order records
- **Payments** - Transaction details and status tracking
- **Relationships** - Foreign key constraints ensuring data integrity

## 🚀 Quick Start

### Prerequisites
- Docker Engine 20.10+
- Docker Compose 2.0+

### Deployment
```bash
# Clone and launch the complete system
docker-compose up --build

# Verify all services are running
docker-compose ps
```

### Access Points
- **Merchant Dashboard**: http://localhost:3000
- **API Documentation**: http://localhost:8000/api-docs
- **Checkout Demo**: http://localhost:3001/demo

## 🔐 Authentication & Security

### Test Credentials
```
Email: test@example.com
Password: [any value]
```

### Security Features
- Merchant API key authentication
- Transaction state validation
- Secure payment method handling
- Timestamp-based audit trails

## 💳 Payment Methods Supported

### Currently Implemented
1. **UPI Payments**
   - Virtual Payment Address validation
   - Real-time status verification
   - Error handling for invalid VPAs

2. **Card Payments**
   - Card transaction simulation
   - Authorization flow
   - Success/failure states

### Future Extensions
- Net Banking integration
- Wallet payments
- International payment methods

## 📊 Merchant Dashboard Features

### Real-time Analytics
- Total transaction count
- Successful payment percentage
- Revenue tracking
- Historical data visualization

### Transaction Management
- Complete payment history
- Search and filter capabilities
- Export functionality
- Detailed transaction views

## 🔧 API Endpoints

### Merchant Operations
```http
POST /api/merchants/register
POST /api/merchants/login
GET  /api/merchants/profile
```

### Payment Operations
```http
POST /api/payments/create-order
POST /api/payments/process
GET  /api/payments/status/:id
GET  /api/payments/history
```

### Checkout Operations
```http
GET  /checkout/:order_id
POST /checkout/verify
```

## 🧪 Testing & Validation

### Integration Testing
1. **Merchant Registration Flow**
2. **Order Creation Process**
3. **Payment Method Testing**
4. **Transaction Status Verification**

### Sample Test Flow
```bash
# 1. Login with test merchant
# 2. Create a new order
# 3. Generate checkout link
# 4. Process test payment
# 5. Verify transaction status
```

## 📈 Performance & Scalability

### Container Optimization
- Lightweight Node.js images
- Database connection pooling
- Stateless API design
- Horizontal scaling support

### Monitoring
- Service health checks
- Database performance metrics
- Transaction latency tracking
- Error rate monitoring

## 🔄 Development Workflow

### Local Development
```bash
# Start specific services
docker-compose up api db

# View logs
docker-compose logs -f api

# Rebuild specific service
docker-compose up --build dashboard
```

### Database Operations
```bash
# Access database console
docker-compose exec db psql -U payment_user payment_db

# Run migrations (if added)
docker-compose exec api npm run migrate
```

## 🚨 Troubleshooting

### Common Issues
1. **Port Conflicts**
   ```bash
   # Check port usage
   netstat -tulpn | grep :8000
   ```

2. **Container Startup Failures**
   ```bash
   # Reset Docker environment
   docker-compose down -v
   docker-compose up --build
   ```

3. **Database Connection Issues**
   ```bash
   # Verify database status
   docker-compose exec db pg_isready
   ```

## 📚 Additional Resources

### API Documentation
- Full endpoint specification available at `/api-docs`
- Example requests and responses
- Error code reference

### Configuration Options
- Custom port assignments
- Database connection parameters
- Session timeout settings
- Logging levels

## 🔮 Future Enhancements

### Planned Features
- Webhook notifications
- Recurring payments
- Advanced analytics
- Mobile SDKs
- Internationalization
- PCI DSS compliance

### Integration Opportunities
- E-commerce platforms
- Mobile applications
- Accounting software
- CRM systems

## 📄 License & Attribution

This project demonstrates enterprise payment system architecture and is intended for educational purposes. Not for production use without significant security enhancements and compliance certification.
