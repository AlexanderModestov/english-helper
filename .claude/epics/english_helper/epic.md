---
name: english_helper
description: OCR-powered English vocabulary learning system that transforms book pages into interactive Telegram-based study sessions
status: planning
created: 2025-09-03T15:22:56Z
prd_reference: .claude/prds/english_helper.md
estimated_duration: 16 weeks
priority: high
---

# Epic: English Helper

## Technical Overview

Transform the English Helper PRD into a production-ready OCR-powered vocabulary learning system built on Telegram's mini app platform. The system consists of three core components: OCR Processing Pipeline, Interactive Learning Engine, and Progress Tracking Analytics.

## Architecture Decision Records

### Technology Stack Selection

**Backend Architecture**
- **Primary Language**: Node.js with TypeScript for rapid development and Telegram API compatibility
- **Framework**: Express.js with async/await patterns for scalable request handling
- **Database**: PostgreSQL for relational user progress data + Redis for session management
- **OCR Service**: Google Cloud Vision API with AWS Textract fallback for reliability
- **AI/ML**: OpenAI GPT-4 API for content generation and exercise creation

**Frontend (Telegram Mini App)**
- **Framework**: React with TypeScript for component reusability
- **Build Tool**: Vite for fast development and optimized production builds
- **UI Library**: Telegram-native components with custom educational interface elements
- **State Management**: Zustand for lightweight client-side state management
- **Offline Support**: Service Workers with IndexedDB for offline study sessions

**Infrastructure**
- **Deployment**: AWS ECS with auto-scaling for variable OCR processing loads
- **CDN**: CloudFront for mini app asset delivery and global performance
- **Monitoring**: DataDog for application performance and user behavior analytics
- **CI/CD**: GitHub Actions with automated testing and deployment pipelines

### Key Architectural Decisions

**OCR Processing Pipeline Design**
```
Photo Upload → Image Preprocessing → OCR Extraction → 
Text Processing → Vocabulary Identification → Content Generation → 
Flashcard Creation → User Notification
```

**Rationale**: Asynchronous processing prevents user blocking while maintaining quality control at each stage.

**Database Schema Strategy**
- **Users**: Telegram user data and learning preferences
- **Sessions**: Book page processing sessions with metadata
- **Vocabulary**: Extracted words with definitions, examples, and context
- **Progress**: Spaced repetition schedules and performance tracking
- **Analytics**: User behavior and learning effectiveness metrics

**Telegram Integration Architecture**
- **Bot Handler**: Webhook-based message processing for photo uploads
- **Mini App**: React SPA served via Telegram's web view container
- **Authentication**: Telegram's native user authentication with JWT tokens
- **Notifications**: Telegram bot messaging for spaced repetition reminders

## Development Phases

### Phase 1: Foundation (Weeks 1-8)

**Sprint 1-2: Core Infrastructure**
- Set up development environment with TypeScript, Express, PostgreSQL
- Implement Telegram bot registration and webhook handling
- Create basic database schema for users, sessions, and vocabulary
- Set up AWS infrastructure with ECS deployment pipeline

**Sprint 3-4: OCR Processing Pipeline**
- Integrate Google Cloud Vision API for text extraction
- Build image preprocessing (rotation, contrast, noise reduction)
- Implement vocabulary identification using frequency analysis
- Create fallback mechanisms for OCR service failures

**Sprint 5-6: Basic Mini App**
- Develop React-based Telegram mini app foundation
- Implement user authentication and session management
- Create basic vocabulary card display and navigation
- Build simple study exercise interface (multiple choice)

**Sprint 7-8: Content Generation**
- Integrate OpenAI API for definition and example generation
- Implement contextual flashcard creation with original sentences
- Build content quality validation and filtering
- Create user progress tracking foundation

### Phase 2: Enhanced Learning (Weeks 9-12)

**Sprint 9-10: Spaced Repetition System**
- Implement SM-2 algorithm for optimal review scheduling
- Build intelligent notification system with user preference learning
- Create performance-based difficulty adjustment algorithms
- Develop progress analytics and retention measurement

**Sprint 11-12: Interactive Exercises**
- Build multiple exercise types (fill-in-blank, comprehension, matching)
- Implement real-time feedback and scoring systems
- Create gamification elements (streaks, badges, progress bars)
- Develop session-based learning tied to specific book pages

### Phase 3: Scale & Polish (Weeks 13-16)

**Sprint 13-14: Performance Optimization**
- Optimize OCR processing for speed and accuracy
- Implement caching strategies for frequently processed content
- Build horizontal scaling for high-traffic scenarios
- Create comprehensive error handling and recovery mechanisms

**Sprint 15-16: Production Readiness**
- Comprehensive testing suite (unit, integration, end-to-end)
- Security audit and GDPR compliance implementation
- User acceptance testing with beta user group
- Production deployment and monitoring setup

## Technical Implementation Details

### OCR Processing Pipeline

**Image Preprocessing Module**
```typescript
interface ImageProcessor {
  enhanceQuality(buffer: Buffer): Promise<Buffer>
  detectOrientation(buffer: Buffer): Promise<number>
  cropToTextRegions(buffer: Buffer): Promise<Buffer[]>
}
```

**Text Extraction Service**
```typescript
interface OCRService {
  extractText(image: Buffer): Promise<OCRResult>
  confidence: number
  fallbackProvider?: OCRService
}

interface OCRResult {
  text: string
  confidence: number
  wordBoundingBoxes: BoundingBox[]
  processingTime: number
}
```

**Vocabulary Identification**
```typescript
interface VocabularyExtractor {
  identifyUnknownWords(text: string, userLevel: string): Promise<string[]>
  generateDefinitions(words: string[]): Promise<VocabularyCard[]>
  createContextualExamples(words: string[], originalText: string): Promise<Example[]>
}
```

### Learning Engine Architecture

**Spaced Repetition Algorithm**
```typescript
interface SpacedRepetition {
  calculateNextReview(performance: number, interval: number): Date
  adjustDifficulty(userSuccess: boolean, currentDifficulty: number): number
  generateStudySession(userId: string): Promise<StudySession>
}
```

**Exercise Generation System**
```typescript
interface ExerciseGenerator {
  createMultipleChoice(vocabulary: VocabularyCard): MultipleChoiceExercise
  createFillInBlank(vocabulary: VocabularyCard): FillInBlankExercise
  createComprehension(vocabulary: VocabularyCard[]): ComprehensionExercise
}
```

### Database Schema Design

**Core Entities**
```sql
-- Users table with Telegram integration
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  telegram_id BIGINT UNIQUE NOT NULL,
  username VARCHAR(255),
  language_level VARCHAR(20) DEFAULT 'intermediate',
  preferences JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Processing sessions for book pages
CREATE TABLE sessions (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  image_hash VARCHAR(64) UNIQUE,
  extracted_text TEXT,
  processing_time INTEGER,
  vocabulary_count INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Vocabulary cards with contextual information
CREATE TABLE vocabulary (
  id SERIAL PRIMARY KEY,
  session_id INTEGER REFERENCES sessions(id),
  word VARCHAR(255) NOT NULL,
  definition TEXT,
  example_sentence TEXT,
  original_context TEXT,
  difficulty_level INTEGER DEFAULT 1,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Progress tracking for spaced repetition
CREATE TABLE user_progress (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  vocabulary_id INTEGER REFERENCES vocabulary(id),
  review_count INTEGER DEFAULT 0,
  success_rate DECIMAL(5,2),
  last_reviewed TIMESTAMP,
  next_review TIMESTAMP,
  interval_days INTEGER DEFAULT 1,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Performance Requirements Implementation

**OCR Processing Optimization**
- Image compression before API calls (target: <2MB per image)
- Parallel processing for multiple text regions
- Result caching for identical image hashes
- Circuit breaker pattern for API reliability

**Mini App Performance**
- Lazy loading for vocabulary cards and exercises
- Service worker caching for offline functionality
- Virtual scrolling for large vocabulary lists
- Progressive web app features for native-like experience

**Scalability Patterns**
- Horizontal scaling with load balancer and multiple ECS tasks
- Database connection pooling and read replicas
- Redis caching for frequently accessed user data
- CDN distribution for static assets and mini app bundles

## Risk Mitigation Strategies

### Technical Risks

**OCR Accuracy Below 90% Target**
- **Mitigation**: Multiple OCR provider integration with confidence scoring
- **Fallback**: Manual correction interface for low-confidence extractions
- **Monitoring**: Real-time accuracy tracking with automated alerts

**Telegram API Rate Limiting**
- **Mitigation**: Intelligent request batching and queue management
- **Fallback**: Progressive backoff with user notification
- **Monitoring**: API usage tracking with predictive alerting

**Mini App Performance Issues**
- **Mitigation**: Comprehensive performance testing on low-end devices
- **Fallback**: Lightweight fallback interface for older phones
- **Monitoring**: Real user monitoring with Core Web Vitals tracking

### Business Risks

**Low User Adoption**
- **Mitigation**: Beta user program with iterative feedback integration
- **Fallback**: Pivot to specific educational institution partnerships
- **Monitoring**: User engagement metrics with cohort analysis

**Content Quality Concerns**
- **Mitigation**: Human review process for auto-generated content
- **Fallback**: Community-driven content validation system
- **Monitoring**: Content quality metrics and user feedback tracking

## Success Metrics & Monitoring

### Technical Performance Indicators
- **OCR Processing Time**: <10 seconds per image (target: <5 seconds)
- **Mini App Load Time**: <3 seconds on mobile networks
- **System Uptime**: 99.5% availability for core features
- **Error Rate**: <1% for critical user flows

### User Engagement Metrics
- **Daily Active Users**: Track growth and retention patterns
- **Session Completion Rate**: Monitor study session engagement
- **Vocabulary Retention**: Measure long-term learning effectiveness
- **User Satisfaction**: Net Promoter Score tracking

### Learning Effectiveness Measures
- **Vocabulary Acquisition Rate**: Words learned per study session
- **Retention Curve**: Memory retention over time intervals
- **Exercise Performance**: Success rates across different exercise types
- **Learning Progress**: Advancement through difficulty levels

## Deployment Strategy

### Development Environment
- Local development with Docker Compose for service dependencies
- Telegram Bot API testing environment with webhook tunneling
- Automated testing pipeline with OCR mock services

### Staging Environment
- AWS staging infrastructure mirroring production
- Beta user group testing with real Telegram integration
- Performance testing with simulated high-traffic scenarios

### Production Deployment
- Blue-green deployment strategy for zero-downtime updates
- Database migrations with rollback capabilities
- Feature flags for gradual rollout of new functionality
- Comprehensive monitoring and alerting infrastructure

## Tasks Created
- [ ] 001.md - Development Environment and Infrastructure Setup (parallel: true)
- [ ] 002.md - Database Schema and Migration Setup (parallel: true)  
- [ ] 003.md - Telegram Bot Registration and Webhook Configuration (parallel: true)
- [ ] 004.md - OCR Processing Pipeline Implementation (parallel: false, depends: [001, 002])
- [ ] 005.md - Image Preprocessing and Enhancement Module (parallel: true)
- [ ] 006.md - Vocabulary Identification and Content Generation (parallel: false, depends: [004])
- [ ] 007.md - Telegram Mini App Foundation and Authentication (parallel: false, depends: [003])
- [ ] 008.md - Vocabulary Card Display and Basic Exercises (parallel: false, depends: [007])
- [ ] 009.md - Spaced Repetition Algorithm Implementation (parallel: false, depends: [002])
- [ ] 010.md - Interactive Exercise Types and Gamification (parallel: false, depends: [008, 009])
- [ ] 011.md - Performance Optimization and Caching (parallel: false, depends: [004, 006, 007])
- [ ] 012.md - Testing, Security, and Production Deployment (parallel: false, depends: [010, 011])

**Total tasks:** 12  
**Parallel tasks:** 4 (001, 002, 003, 005)  
**Sequential tasks:** 8  
**Estimated total effort:** 168-208 hours (16 weeks)

---

This epic transforms the English Helper PRD into a concrete technical implementation plan that maintains the original vision while providing clear architectural guidance for development teams. The phased approach ensures iterative delivery of value while building toward the complete vocabulary learning system.