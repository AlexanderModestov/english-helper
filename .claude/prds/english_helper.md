---
name: english_helper
description: OCR-powered English vocabulary learning system that transforms book pages into interactive Telegram-based study sessions
status: backlog
created: 2025-09-03T15:07:50Z
---

# PRD: English Helper

## Executive Summary

English Helper is a revolutionary language learning tool that transforms traditional book-based vocabulary acquisition into a seamless, gamified digital experience. Users photograph book pages to instantly generate personalized vocabulary cards, interactive exercises, and spaced repetition schedules—all within Telegram's native mini app ecosystem.

**Core Value Proposition:** "Transform any English book into personalized, interactive learning content in under 10 seconds"

## Problem Statement

**The Traditional Vocabulary Learning Pain Points:**

Current manual process for book-based vocabulary learning is inefficient and unsustainable:
- **Reading Interruption**: Stopping to look up unknown words breaks reading flow
- **Manual Labor**: Writing vocabulary cards by hand is time-consuming and error-prone  
- **Poor Review Systems**: Physical flashcards get lost, forgotten, or reviewed inconsistently
- **No Progress Tracking**: No visibility into vocabulary retention or learning effectiveness
- **Context Loss**: Words learned in isolation without original sentence context
- **Low Retention**: Most manually collected vocabulary is forgotten within days

**Why This Matters Now:**
- Growing population of English learners using textbooks and literature
- Mobile-first learning preferences among students
- Telegram's mini app ecosystem provides friction-free deployment
- OCR technology now accurate enough for reliable text extraction
- Spaced repetition algorithms proven to improve long-term retention

## User Stories

### Primary Persona: Intermediate English Learner "Maria"
- **Profile**: University student reading English literature, encounters 10-15 unknown words per page
- **Current Pain**: Spends 5+ minutes per page looking up words, disrupting reading comprehension
- **Goal**: Learn new vocabulary systematically without interrupting reading flow

### User Journey Scenarios

**Scenario 1: Reading Session**
```
As Maria reading "Pride and Prejudice"
When I encounter unfamiliar words on a page
I want to photograph the page with one tap
So that I can continue reading without losing focus
And receive vocabulary cards later for systematic review
```

**Scenario 2: Study Session**
```  
As Maria with accumulated vocabulary cards
When I have 15 minutes for language practice
I want to access interactive exercises based on my recent reading
So that I can reinforce new words with contextual understanding
And track my progress toward vocabulary goals
```

**Scenario 3: Long-term Retention**
```
As Maria reviewing previously learned vocabulary
When words are scheduled for spaced repetition
I want to receive smart reminders with context-rich exercises
So that vocabulary moves from short-term to long-term memory
And I can measure my actual retention rates
```

## Requirements

### Functional Requirements

**Core OCR Processing Pipeline**
- FR1: Photo capture through Telegram bot interface
- FR2: OCR text extraction with >90% accuracy rate  
- FR3: Automatic vocabulary identification (unknown/difficult words)
- FR4: Definition and example sentence generation
- FR5: Contextual flashcard creation with original sentences

**Interactive Learning Experience**
- FR6: Telegram mini app for rich study sessions
- FR7: Multiple exercise types (fill-in-blank, multiple choice, comprehension)
- FR8: Session-based learning tied to specific book pages
- FR9: Real-time feedback and scoring
- FR10: Progress streaks and achievement badges

**Intelligent Scheduling System**
- FR11: Spaced repetition algorithm implementation
- FR12: Personalized review scheduling based on performance
- FR13: Smart notification system for optimal learning times
- FR14: Adaptive difficulty adjustment based on user success rates

**Progress Tracking & Analytics**
- FR15: Vocabulary retention measurement over time
- FR16: Learning analytics dashboard
- FR17: Book-level progress tracking
- FR18: Performance trends and insights

### Non-Functional Requirements

**Performance & Reliability**
- NFR1: OCR processing completed within 10 seconds of photo submission
- NFR2: Mini app loads within 3 seconds on mobile devices
- NFR3: 99.5% uptime for core learning features
- NFR4: Support for concurrent processing of 1000+ photos per hour

**User Experience**
- NFR5: Single-tap photo capture with automatic processing
- NFR6: Offline-capable mini app for study sessions
- NFR7: Cross-platform compatibility (iOS, Android, Desktop Telegram)
- NFR8: Intuitive interface requiring no tutorial

**Security & Privacy**
- NFR9: End-to-end encryption for user content
- NFR10: GDPR compliance for European users
- NFR11: No permanent storage of book page images
- NFR12: Anonymous analytics data collection only

**Scalability**
- NFR13: Horizontally scalable OCR processing pipeline
- NFR14: Support for 10,000+ daily active users
- NFR15: Multi-language OCR support (foundation for future expansion)

## Success Criteria

### Primary Metrics (Must Achieve)
- **Processing Accuracy**: >90% OCR text extraction accuracy rate
- **User Engagement**: >70% of users complete 3+ study sessions per week
- **Learning Effectiveness**: >70% vocabulary retention rate after 30 days
- **Workflow Efficiency**: <30 seconds from photo to first study session
- **User Satisfaction**: Net Promoter Score >8/10

### Secondary Metrics (Target Goals)  
- **Retention Rate**: >60% monthly active user retention
- **Session Completion**: >85% study session completion rate
- **Processing Speed**: <5 second average OCR processing time
- **Content Quality**: <5% false positive vocabulary identification
- **Platform Growth**: 500+ users within first 3 months

### Success Scenarios
1. **Maria's Success Story**: Increases vocabulary acquisition rate by 300% while maintaining reading enjoyment
2. **Classroom Integration**: Teachers adopt system for literature-based vocabulary instruction
3. **Organic Growth**: Users photograph and share interesting vocabulary discoveries
4. **Learning Outcomes**: Measurable improvement in English reading comprehension scores

## Constraints & Assumptions

### Technical Constraints
- **Platform Dependency**: Limited to Telegram's mini app capabilities and API restrictions
- **OCR Limitations**: Accuracy depends on image quality, lighting, and text clarity
- **Processing Resources**: Cloud processing costs scale with user adoption
- **API Rate Limits**: Telegram bot API throttling may affect peak usage periods

### Business Constraints  
- **Development Timeline**: 16-week development cycle for MVP launch
- **Team Resources**: Single full-stack developer with AI/ML consultation
- **Budget Limitations**: $5,000 monthly cloud infrastructure budget
- **Monetization Delay**: Free tier required for initial user acquisition

### Key Assumptions
- **User Behavior**: Users will consistently photograph pages rather than manually typing words
- **Technology Reliability**: OCR services maintain >90% accuracy for book text
- **Market Demand**: Sufficient demand among Telegram users for education-focused mini apps
- **Content Quality**: Auto-generated definitions and examples provide educational value
- **Platform Stability**: Telegram mini app ecosystem remains stable and supported

## Out of Scope

### Explicitly NOT Building
- **Grammar Correction Tools**: Focus is vocabulary acquisition, not grammar improvement
- **Translation Services**: Not building general-purpose translation features
- **Social Features**: No user-to-user interaction or community features in MVP
- **Multi-Language Learning**: English-only for initial release
- **Handwriting Recognition**: Photos of handwritten text not supported
- **Audio/Pronunciation**: No speech recognition or text-to-speech features
- **Offline OCR Processing**: Requires internet connectivity for text extraction

### Future Considerations (Not MVP)
- **Web Application**: Telegram-native only for initial release
- **Advanced Analytics**: Basic progress tracking only, no detailed learning science metrics
- **Custom Vocabulary Lists**: System-generated content only, no manual word entry
- **Integration APIs**: No third-party integrations with other learning platforms

## Dependencies

### External Dependencies
- **Telegram Bot API**: Core platform for user interaction and mini app hosting
- **OCR Service Provider**: Google Cloud Vision API or equivalent for text extraction
- **Definition Service**: Dictionary API for word definitions and example sentences
- **Cloud Infrastructure**: AWS/GCP for scalable processing and data storage
- **AI/ML Services**: GPT API for content generation and exercise creation

### Internal Dependencies
- **Design System**: UI/UX design for Telegram mini app interface
- **Backend Architecture**: Scalable API design for processing pipeline
- **Database Design**: User progress tracking and vocabulary storage schema
- **Testing Infrastructure**: Automated testing for OCR accuracy and user flows
- **Monitoring/Analytics**: Application performance and user behavior tracking

### Critical Path Dependencies
1. **Telegram Mini App Approval**: Must be approved for Telegram mini app deployment
2. **OCR Service Reliability**: Backup providers required for service continuity  
3. **Definition Data Quality**: Curated dictionary sources for accurate learning content
4. **Mobile Performance**: Optimization for low-bandwidth and older devices

### Risk Mitigation
- **API Failures**: Multiple OCR provider fallbacks configured
- **Platform Changes**: Regular monitoring of Telegram API updates and deprecations
- **Content Quality**: Human review process for auto-generated educational content
- **Scale Challenges**: Load testing and gradual rollout strategy planned

## Implementation Phases

### Phase 1: Core MVP (Weeks 1-8)
- Basic photo upload and OCR processing
- Simple vocabulary card generation
- Mini app with basic study exercises
- User progress tracking foundation

### Phase 2: Enhanced Learning (Weeks 9-12)
- Spaced repetition algorithm implementation
- Multiple exercise types and gamification
- Analytics dashboard and progress insights
- Performance optimization and bug fixes

### Phase 3: Scale & Polish (Weeks 13-16)  
- Advanced OCR accuracy improvements
- Smart notification system
- Comprehensive testing and quality assurance
- Production deployment and monitoring setup

---

*This PRD represents a systematic approach to transforming traditional book-based English learning into an engaging, measurable, and highly efficient digital experience that preserves the contextual richness of literary vocabulary acquisition.*