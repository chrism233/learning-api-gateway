# Learning Roadmap: API Gateway - Kong, NGINX, & Cloud Gateways

## Your Learning Journey

Master **API Gateways** - the entry point for all your microservices. Essential for production architectures.

## What is an API Gateway?

**API Gateway** is a server that acts as a single entry point for a collection of microservices. It handles:
- **Routing**: Direct requests to correct service
- **Authentication**: JWT, OAuth, API keys
- **Rate Limiting**: Prevent abuse
- **Load Balancing**: Distribute traffic
- **Monitoring**: Centralized logging and metrics
- **Transformation**: Request/response modification

### Why API Gateway?
- 🚪 **Single Entry Point**: One URL for all services
- 🔒 **Security**: Authentication and authorization
- 📊 **Observability**: Centralized metrics and logs
- ⚡ **Performance**: Caching, compression
- 💼 **Production Standard**: Every company uses one

### Gateway Options

| Gateway | Type | Complexity | Best For |
|---------|------|------------|----------|
| **Kong** | Open source | Medium | Features, plugins |
| **NGINX** | Open source | Low-Medium | Performance, simple |
| **Traefik** | Cloud-native | Low | Kubernetes-native |
| **AWS API Gateway** | Managed | Low | AWS ecosystem |
| **Apigee** | Enterprise | High | Large orgs |

## Prerequisites (Week 0)

- [ ] HTTP/REST fundamentals
- [ ] Basic networking (DNS, load balancing)
- [ ] Docker basics
- [ ] Kubernetes knowledge helpful
- [ ] Completed Kafka basics (will integrate!)

**Time**: 1 hour
**Cost**: $0

## Phase 1: API Gateway Fundamentals (Week 1)

### Goal
Understand gateway concepts and basic routing.

### Exercises
1. **Exercise 01: Why API Gateways?** ⭐ START HERE
   - Microservices without gateway (problems)
   - Microservices with gateway (benefits)
   - Architecture patterns
   - BFF (Backend for Frontend)
   - **Time**: 2-3 hours
   - **Theory**: Critical for understanding

2. **Exercise 02: NGINX as Reverse Proxy**
   - Install NGINX
   - Configure proxy_pass
   - Upstream servers
   - Load balancing algorithms
   - **Time**: 3-4 hours

3. **Exercise 03: NGINX Advanced**
   - SSL termination
   - Caching
   - Compression (gzip)
   - Request/response headers
   - **Time**: 3-4 hours

4. **Exercise 04: Kong Gateway Basics**
   - Install Kong (Docker)
   - Services and Routes
   - Admin API
   - Kong Manager UI
   - **Time**: 3-4 hours

5. **Exercise 05: Kong Plugins**
   - Rate limiting
   - Authentication (key-auth)
   - Logging
   - Request transformation
   - **Time**: 3-4 hours

**Checkpoint**: ✅ Basic gateway working, routing requests

**Total Time**: 14-19 hours

## Phase 2: Authentication & Security (Week 2)

### Exercises
6. **Exercise 06: API Key Authentication**
   - Generate API keys
   - Kong key-auth plugin
   - Key management
   - Rotation strategies
   - **Time**: 2-3 hours

7. **Exercise 07: JWT Authentication** ⭐ IMPORTANT
   - JWT basics
   - Kong JWT plugin
   - Token validation
   - Claims-based authorization
   - **Time**: 4-5 hours

8. **Exercise 08: OAuth 2.0**
   - OAuth flows
   - Kong OAuth plugin
   - Client credentials
   - Authorization code flow
   - **Time**: 5-6 hours

9. **Exercise 09: CORS Configuration**
   - CORS plugin
   - Allowed origins
   - Preflight requests
   - Headers configuration
   - **Time**: 2-3 hours

10. **Exercise 10: IP Restriction & ACLs**
    - Whitelist/blacklist IPs
    - ACL plugin
    - Group-based access
    - **Time**: 2-3 hours

**Checkpoint**: ✅ Secured APIs with multiple auth methods

**Total Time**: 15-20 hours

## Phase 3: Rate Limiting & Performance (Week 3)

### Exercises
11. **Exercise 11: Rate Limiting Strategies**
    - Per consumer
    - Per credential
    - Per IP
    - Sliding window vs fixed window
    - **Time**: 3-4 hours

12. **Exercise 12: Caching**
    - Proxy caching plugin
    - Cache TTL strategies
    - Cache invalidation
    - Redis for distributed cache
    - **Time**: 4-5 hours

13. **Exercise 13: Load Balancing**
    - Round-robin
    - Least connections
    - Hash-based (consistent hashing)
    - Health checks
    - **Time**: 3-4 hours

14. **Exercise 14: Circuit Breaker**
    - Detect failures
    - Fallback responses
    - Recovery mechanisms
    - **Time**: 3-4 hours

15. **Exercise 15: Request/Response Transformation**
    - Modify headers
    - Transform body
    - Add/remove fields
    - Template-based transformation
    - **Time**: 3-4 hours

**Checkpoint**: ✅ High-performance, resilient gateway

**Total Time**: 16-21 hours

## Phase 4: Observability & Monitoring (Week 4)

### Exercises
16. **Exercise 16: Logging**
    - Access logs
    - Kong logging plugins
    - Structured logging (JSON)
    - Log aggregation (ELK)
    - **Time**: 3-4 hours
    - **Integration**: Elasticsearch!

17. **Exercise 17: Metrics & Monitoring**
    - Prometheus plugin
    - Key metrics (latency, throughput, errors)
    - StatsD integration
    - **Time**: 3-4 hours
    - **Integration**: Prometheus path!

18. **Exercise 18: Distributed Tracing**
    - OpenTelemetry plugin
    - Trace context propagation
    - Jaeger integration
    - **Time**: 4-5 hours
    - **Integration**: Observability path!

19. **Exercise 19: Grafana Dashboards**
    - Kong dashboard
    - API performance metrics
    - Error rates and p99 latency
    - **Time**: 3-4 hours

20. **Exercise 20: Alerting**
    - Alert rules
    - SLOs for APIs
    - Notification channels
    - **Time**: 2-3 hours

**Checkpoint**: ✅ Full observability for APIs

**Total Time**: 15-20 hours

## Phase 5: Kubernetes Integration (Week 5)

### Exercises
21. **Exercise 21: Kong Ingress Controller** ⭐ K8S NATIVE
    - Install Kong Ingress Controller
    - Ingress resources
    - KongPlugin CRDs
    - Service annotations
    - **Time**: 4-5 hours
    - **Integration**: Your K8s knowledge!

22. **Exercise 22: Traefik on Kubernetes**
    - Install Traefik
    - IngressRoute CRD
    - Middlewares
    - Automatic service discovery
    - **Time**: 4-5 hours

23. **Exercise 23: NGINX Ingress Controller**
    - Install NGINX Ingress
    - Annotations
    - TLS/SSL certificates
    - Cert-manager integration
    - **Time**: 4-5 hours

24. **Exercise 24: Service Mesh vs API Gateway**
    - When to use each
    - Istio Gateway
    - Combined approach
    - **Time**: 3-4 hours

25. **Exercise 25: Multi-Cluster Gateway**
    - Route across clusters
    - Global load balancing
    - Disaster recovery
    - **Time**: 4-5 hours

**Checkpoint**: ✅ Gateway running on Kubernetes

**Total Time**: 19-24 hours

## Phase 6: Advanced Patterns (Week 6)

### Exercises
26. **Exercise 26: GraphQL Gateway**
    - GraphQL proxy
    - Schema stitching
    - Caching GraphQL queries
    - **Time**: 4-5 hours

27. **Exercise 27: gRPC Gateway**
    - gRPC transcoding
    - HTTP/2 support
    - Protocol buffers
    - **Time**: 4-5 hours
    - **Integration**: gRPC path!

28. **Exercise 28: WebSocket Proxying**
    - WebSocket support
    - Sticky sessions
    - Load balancing WebSockets
    - **Time**: 3-4 hours

29. **Exercise 29: API Versioning**
    - URL-based (v1, v2)
    - Header-based
    - Content negotiation
    - Deprecation strategies
    - **Time**: 3-4 hours

30. **Exercise 30: Custom Plugins**
    - Write Kong plugin (Lua)
    - Plugin development
    - Test and deploy
    - **Time**: 5-6 hours

**Checkpoint**: ✅ Advanced gateway patterns mastered

**Total Time**: 19-24 hours

## Phase 7: Production & Scale (Week 7-8)

### Exercises
31. **Exercise 31: High Availability**
    - Multiple gateway instances
    - Database HA (PostgreSQL)
    - Session persistence
    - **Time**: 4-5 hours

32. **Exercise 32: Multi-Environment Setup**
    - Dev, Staging, Production
    - Configuration management
    - Environment-specific routes
    - **Time**: 3-4 hours

33. **Exercise 33: Security Hardening**
    - WAF (Web Application Firewall)
    - DDoS protection
    - Request validation
    - Bot detection
    - **Time**: 4-5 hours

34. **Exercise 34: Developer Portal**
    - Kong Dev Portal
    - API documentation
    - Self-service onboarding
    - API marketplace
    - **Time**: 5-6 hours

35. **Exercise 35: Cost Optimization**
    - Right-size instances
    - Caching strategies
    - Compression
    - Connection pooling
    - **Time**: 3-4 hours

**Checkpoint**: ✅ Production-ready, scaled gateway

**Total Time**: 19-24 hours

## Phase 8: Complete Project (Week 9-10)

### Project: Microservices Platform with API Gateway

**Architecture**:
```
Internet → Kong Gateway → Microservices
                ↓
            [Rate Limiting, Auth, Logging]
                ↓
        [Kafka, MongoDB, ClickHouse]
                ↓
          [Prometheus, Grafana]
```

**Services Behind Gateway**:
1. User Service (authentication)
2. Order Service (Kafka producer)
3. Inventory Service
4. Analytics Service (ClickHouse)
5. WebSocket notifications

**Gateway Features**:
- JWT authentication
- Per-user rate limiting (1000 req/min)
- Caching (60-second TTL)
- Logging to Elasticsearch
- Metrics to Prometheus
- Circuit breaker
- API versioning (v1, v2)

**Deliverables**:
- Kong configuration
- All plugins configured
- Grafana dashboard
- API documentation
- Load testing results
- Deployment on K8s

**Time**: 30-40 hours

**Total Time**: 30-40 hours

## Complete Learning Time

| Phase | Hours | Weeks |
|-------|-------|-------|
| Phase 1: Fundamentals | 14-19 | 1 |
| Phase 2: Security | 15-20 | 1 |
| Phase 3: Performance | 16-21 | 1 |
| Phase 4: Observability | 15-20 | 1 |
| Phase 5: Kubernetes | 19-24 | 1 |
| Phase 6: Advanced | 19-24 | 1 |
| Phase 7: Production | 19-24 | 2 |
| Phase 8: Project | 30-40 | 2 |
| **Total** | **147-192** | **10** |

## Gateway Comparison

### Kong
**Pros**: Feature-rich, great plugins, developer portal  
**Cons**: Needs PostgreSQL/Cassandra, more complex  
**Use**: Need lots of features, willing to manage DB

### NGINX
**Pros**: Very fast, simple, battle-tested  
**Cons**: Limited features, manual configuration  
**Use**: Simple routing, maximum performance

### Traefik
**Pros**: Kubernetes-native, auto-discovery, simple  
**Cons**: Fewer enterprise features  
**Use**: Kubernetes deployments, modern stack

### AWS API Gateway
**Pros**: Fully managed, integrates with Lambda  
**Cons**: AWS-only, can get expensive  
**Use**: Serverless architectures, all-in on AWS

## Kong Architecture

```
Client → Kong Gateway → Upstream Service
         ├─ Plugins (auth, rate-limit, etc.)
         ├─ Load Balancer
         └─ Database (PostgreSQL)
```

**DB-less mode**: Configuration via declarative YAML (simpler!)

## Integration with Other Paths

### Kafka
- Gateway publishes events to Kafka
- API endpoints trigger Kafka messages
- Event-driven microservices

### Kubernetes
- Kong Ingress Controller
- Native K8s integration
- Service discovery

### Observability
- Metrics to Prometheus
- Logs to Elasticsearch
- Traces to Jaeger

### CI/CD
- Automate gateway configuration
- GitOps for routes and plugins
- Test gateway changes

## Common Use Cases

### 1. **Microservices Gateway**
Single entry point for 10+ services.

### 2. **API Monetization**
Rate limiting per tier (free, pro, enterprise).

### 3. **Legacy Modernization**
New APIs in front of old systems.

### 4. **Multi-Cloud**
Route to services in AWS, GCP, on-prem.

### 5. **Mobile BFF**
Optimized endpoints for mobile apps.

## Success Metrics

You've mastered API Gateways when:

✅ Can set up Kong/NGINX from scratch  
✅ Understand auth patterns (JWT, OAuth)  
✅ Can configure rate limiting and caching  
✅ Gateway running on Kubernetes  
✅ Full observability (logs, metrics, traces)  
✅ Know when to use which gateway  
✅ Production-ready configuration  

## Resources

### Official Docs
- **Kong**: docs.konghq.com
- **NGINX**: nginx.org/en/docs
- **Traefik**: doc.traefik.io

### Books
- **"Designing APIs with Swagger and OpenAPI"**
- **"API Security in Action"**

### Learning
- **Kong Academy** (free courses)
- **NGINX tutorials**

## You've Got This! 🚪

API Gateways are the front door to your services - make it secure, fast, and observable!

**Start with Phase 1 (NGINX basics), then move to Kong for features. Deploy on K8s in Phase 5!** ⚡🔒
