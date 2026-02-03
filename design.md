# Design Document: IdeaFlow AI

## Overview

IdeaFlow AI is designed as a modular, human-centric content creation platform that transforms single topics into multi-format digital content through a structured workflow. The system emphasizes human oversight at every stage while leveraging AI for efficiency and creativity enhancement.

The architecture follows a microservices pattern with clearly defined components, each handling specific responsibilities in the content creation pipeline. The central design principle is maintaining a single source of truth (long-form content) from which all other formats are derived, ensuring consistency and quality across platforms.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    UI[User Interface] --> WF[Workflow Orchestrator]
    WF --> RA[Research Agent]
    WF --> CA[Content Agent]
    WF --> TA[Transformation Agent]
    WF --> VA[Visual Agent]
    WF --> AA[Audio Agent]
    WF --> DA[Distribution Agent]
    
    RA --> KS[Knowledge Store]
    CA --> CS[Content Store]
    TA --> CS
    VA --> CS
    AA --> CS
    DA --> CS
    
    WF --> HR[Human Review Interface]
    HR --> UI
    
    EG[Ethics Guardian] --> CA
    EG --> TA
    EG --> VA
    EG --> AA
```

### Component Architecture

The system is built around six core agents, each with single responsibility:

1. **Research Agent**: Topic analysis and angle generation
2. **Content Agent**: Long-form content creation and editing
3. **Transformation Agent**: Platform-specific content adaptation
4. **Visual Agent**: Image prompt generation for different aspect ratios
5. **Audio Agent**: Podcast and video script creation
6. **Distribution Agent**: Content distribution planning

### Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant WF as Workflow Orchestrator
    participant RA as Research Agent
    participant CA as Content Agent
    participant TA as Transformation Agent
    participant HR as Human Review
    
    U->>WF: Submit Topic
    WF->>RA: Research Topic
    RA->>HR: Present Angles
    HR->>U: Review & Select
    U->>WF: Approve Angle
    WF->>CA: Create Long-form Content
    CA->>HR: Present Draft
    HR->>U: Review & Edit
    U->>WF: Approve Content
    WF->>TA: Transform to Platforms
    TA->>HR: Present Formats
    HR->>U: Final Review
```

## Components and Interfaces

### 1. Workflow Orchestrator

**Responsibility**: Central coordination of the content creation pipeline

**Key Functions**:
- Manages workflow state and progression
- Coordinates between agents
- Enforces human-in-the-loop checkpoints
- Handles error recovery and rollback

**Interface**:
```typescript
interface WorkflowOrchestrator {
  startWorkflow(topic: string): WorkflowSession
  progressWorkflow(sessionId: string, approval: ApprovalData): void
  getWorkflowStatus(sessionId: string): WorkflowStatus
  rollbackToStage(sessionId: string, stage: WorkflowStage): void
}
```

### 2. Research Agent

**Responsibility**: Topic analysis and content angle generation

**Key Functions**:
- Conducts research on provided topics
- Generates multiple content angles
- Provides supporting information for each angle
- Maintains research context for content creation

**Interface**:
```typescript
interface ResearchAgent {
  researchTopic(topic: string): ResearchResults
  generateAngles(research: ResearchResults): ContentAngle[]
  enrichAngle(angle: ContentAngle): EnrichedAngle
}
```

### 3. Content Agent

**Responsibility**: Long-form content creation and management

**Key Functions**:
- Creates structured outlines from selected angles
- Generates detailed long-form content drafts
- Applies ethical guidelines and tone consistency
- Manages content versioning and edits

**Interface**:
```typescript
interface ContentAgent {
  createOutline(angle: ContentAngle): ContentOutline
  generateDraft(outline: ContentOutline): LongFormContent
  applyEdits(content: LongFormContent, edits: EditInstructions): LongFormContent
  validateEthics(content: LongFormContent): EthicsReport
}
```

### 4. Transformation Agent

**Responsibility**: Platform-specific content adaptation

**Key Functions**:
- Transforms long-form content to platform formats
- Applies platform-specific constraints and best practices
- Maintains tone consistency across transformations
- Handles character limits and formatting requirements

**Supported Platforms**:
- LinkedIn (3000 character limit, professional tone)
- Instagram (2200 character limit, visual-first approach)
- Facebook (63,206 character limit, community-focused)
- Reddit (40,000 character limit, discussion-oriented)
- Substack (unlimited, newsletter format)
- X/Twitter (280 character threads, concise messaging)

**Interface**:
```typescript
interface TransformationAgent {
  transformToLinkedIn(content: LongFormContent): LinkedInPost
  transformToInstagram(content: LongFormContent): InstagramPost
  transformToFacebook(content: LongFormContent): FacebookPost
  transformToReddit(content: LongFormContent): RedditPost
  transformToSubstack(content: LongFormContent): SubstackArticle
  transformToXThread(content: LongFormContent): XThread
}
```

### 5. Visual Agent

**Responsibility**: Visual content prompt generation

**Key Functions**:
- Generates image prompts based on content themes
- Creates prompts for multiple aspect ratios
- Ensures visual consistency with content tone
- Provides platform-specific visual recommendations

**Supported Aspect Ratios**:
- Square (1:1) - Instagram posts, LinkedIn
- Landscape (16:9) - Facebook, LinkedIn articles
- Portrait (9:16) - Instagram stories, TikTok

**Interface**:
```typescript
interface VisualAgent {
  generateImagePrompts(content: LongFormContent): ImagePromptSet
  createSquarePrompt(theme: ContentTheme): ImagePrompt
  createLandscapePrompt(theme: ContentTheme): ImagePrompt
  createPortraitPrompt(theme: ContentTheme): ImagePrompt
}
```

### 6. Audio Agent

**Responsibility**: Audio and video script generation

**Key Functions**:
- Creates podcast scripts from long-form content
- Generates short-video scripts for social platforms
- Adapts written content for spoken delivery
- Maintains content accuracy in audio format

**Interface**:
```typescript
interface AudioAgent {
  createPodcastScript(content: LongFormContent): PodcastScript
  createVideoScript(content: LongFormContent, duration: VideoDuration): VideoScript
  adaptForSpeech(text: string): SpokenText
}
```

### 7. Distribution Agent

**Responsibility**: Content distribution planning

**Key Functions**:
- Analyzes created content formats
- Suggests optimal platform distribution
- Recommends posting timing and sequence
- Creates simple, actionable distribution plans

**Interface**:
```typescript
interface DistributionAgent {
  createDistributionPlan(contentSet: ContentSet): DistributionPlan
  suggestPlatforms(contentType: ContentType): Platform[]
  recommendTiming(platforms: Platform[]): TimingPlan
}
```

### 8. Ethics Guardian

**Responsibility**: Ethical content validation across all agents

**Key Functions**:
- Validates content against ethical guidelines
- Prevents clickbait and misinformation
- Ensures platform etiquette compliance
- Maintains human-centric writing style

**Interface**:
```typescript
interface EthicsGuardian {
  validateContent(content: any): EthicsValidation
  checkForClickbait(text: string): ClickbaitReport
  verifyPlatformEtiquette(content: any, platform: Platform): EtiquetteReport
  ensureHumanStyle(text: string): StyleReport
}
```

## Data Models

### Core Data Structures

```typescript
// Workflow Management
interface WorkflowSession {
  id: string
  topic: string
  currentStage: WorkflowStage
  createdAt: Date
  userId: string
  status: 'active' | 'paused' | 'completed' | 'failed'
}

enum WorkflowStage {
  TOPIC_INPUT = 'topic_input',
  RESEARCH = 'research',
  ANGLE_SELECTION = 'angle_selection',
  CONTENT_CREATION = 'content_creation',
  CONTENT_REVIEW = 'content_review',
  TRANSFORMATION = 'transformation',
  VISUAL_CREATION = 'visual_creation',
  AUDIO_CREATION = 'audio_creation',
  DISTRIBUTION_PLANNING = 'distribution_planning',
  FINAL_REVIEW = 'final_review',
  COMPLETED = 'completed'
}

// Content Models
interface LongFormContent {
  id: string
  title: string
  outline: ContentOutline
  body: string
  wordCount: number
  tone: ContentTone
  theme: ContentTheme
  createdAt: Date
  lastModified: Date
  version: number
}

interface ContentAngle {
  id: string
  title: string
  description: string
  targetAudience: string
  keyPoints: string[]
  researchSupport: ResearchPoint[]
  estimatedEngagement: 'low' | 'medium' | 'high'
}

interface ContentOutline {
  introduction: string
  mainPoints: OutlinePoint[]
  conclusion: string
  callToAction?: string
}

interface OutlinePoint {
  heading: string
  subPoints: string[]
  supportingData?: string
}

// Platform-Specific Models
interface LinkedInPost {
  content: string
  hashtags: string[]
  characterCount: number
  suggestedImagePrompt?: string
}

interface InstagramPost {
  caption: string
  hashtags: string[]
  characterCount: number
  imagePrompts: ImagePrompt[]
  storyVersion?: string
}

interface XThread {
  tweets: Tweet[]
  totalTweets: number
  threadSummary: string
}

interface Tweet {
  content: string
  characterCount: number
  position: number
  hashtags?: string[]
}

// Visual Content Models
interface ImagePrompt {
  prompt: string
  aspectRatio: '1:1' | '16:9' | '9:16'
  style: 'professional' | 'casual' | 'artistic' | 'minimal'
  colorScheme?: string
  platform: Platform[]
}

interface ImagePromptSet {
  square: ImagePrompt
  landscape: ImagePrompt
  portrait: ImagePrompt
  theme: ContentTheme
}

// Audio Content Models
interface PodcastScript {
  title: string
  introduction: string
  mainContent: ScriptSection[]
  conclusion: string
  estimatedDuration: number // in minutes
  speakingNotes: string[]
}

interface VideoScript {
  title: string
  duration: VideoDuration
  scenes: VideoScene[]
  voiceover: string
  visualCues: string[]
}

interface VideoScene {
  timeStart: number
  timeEnd: number
  content: string
  visualDescription: string
  transitionNote?: string
}

enum VideoDuration {
  SHORT = 'short', // 15-30 seconds
  MEDIUM = 'medium', // 1-3 minutes
  LONG = 'long' // 5-10 minutes
}

// Distribution Models
interface DistributionPlan {
  contentSet: ContentSet
  platformRecommendations: PlatformRecommendation[]
  timingPlan: TimingPlan
  sequenceOrder: DistributionSequence[]
}

interface PlatformRecommendation {
  platform: Platform
  content: any
  reasoning: string
  priority: 'high' | 'medium' | 'low'
  estimatedReach: string
}

interface TimingPlan {
  primaryPost: Date
  followUpPosts: ScheduledPost[]
  crossPromotionTiming: Date[]
}

interface DistributionSequence {
  order: number
  platform: Platform
  delayAfterPrevious: number // in hours
  crossReferenceOthers: boolean
}

// Supporting Models
enum Platform {
  LINKEDIN = 'linkedin',
  INSTAGRAM = 'instagram',
  FACEBOOK = 'facebook',
  REDDIT = 'reddit',
  SUBSTACK = 'substack',
  X_TWITTER = 'x_twitter'
}

enum ContentTone {
  PROFESSIONAL = 'professional',
  CASUAL = 'casual',
  EDUCATIONAL = 'educational',
  INSPIRATIONAL = 'inspirational',
  CONVERSATIONAL = 'conversational'
}

interface ContentTheme {
  primary: string
  secondary: string[]
  mood: 'serious' | 'light' | 'motivational' | 'informative'
  visualStyle: 'modern' | 'classic' | 'minimalist' | 'vibrant'
}

// Ethics and Validation Models
interface EthicsValidation {
  isValid: boolean
  violations: EthicsViolation[]
  suggestions: string[]
  confidence: number
}

interface EthicsViolation {
  type: 'clickbait' | 'misinformation' | 'inappropriate_tone' | 'platform_violation'
  severity: 'low' | 'medium' | 'high'
  description: string
  suggestedFix: string
}

// Human Review Models
interface ApprovalData {
  approved: boolean
  feedback?: string
  edits?: EditInstructions
  skipToStage?: WorkflowStage
}

interface EditInstructions {
  type: 'content_edit' | 'tone_adjustment' | 'structure_change' | 'addition' | 'removal'
  target: string // section or element to edit
  instruction: string
  priority: 'required' | 'suggested'
}
```

## Error Handling

### Error Categories

1. **Input Validation Errors**
   - Invalid or empty topic inputs
   - Malformed user feedback
   - Missing required approvals

2. **Content Generation Errors**
   - AI service failures
   - Content quality issues
   - Ethics violations

3. **Platform Integration Errors**
   - Character limit violations
   - Format incompatibilities
   - Platform-specific constraint failures

4. **System Errors**
   - Database connectivity issues
   - Service timeouts
   - Memory or processing limits

### Error Recovery Strategies

```typescript
interface ErrorHandler {
  handleInputError(error: InputError): ErrorResponse
  handleGenerationError(error: GenerationError): ErrorResponse
  handlePlatformError(error: PlatformError): ErrorResponse
  handleSystemError(error: SystemError): ErrorResponse
}

interface ErrorResponse {
  canRecover: boolean
  recoveryAction: RecoveryAction
  userMessage: string
  fallbackOptions: FallbackOption[]
}

enum RecoveryAction {
  RETRY_WITH_SAME_INPUT = 'retry_same',
  RETRY_WITH_MODIFIED_INPUT = 'retry_modified',
  ROLLBACK_TO_PREVIOUS_STAGE = 'rollback',
  MANUAL_INTERVENTION_REQUIRED = 'manual',
  SKIP_OPTIONAL_STEP = 'skip'
}
```

### Graceful Degradation

- If visual content generation fails, continue with text-only formats
- If specific platform transformation fails, provide generic format
- If research agent fails, allow manual angle input
- If ethics validation fails, flag for manual review

## Testing Strategy

The testing approach combines unit testing for specific functionality with property-based testing for universal correctness properties. This dual approach ensures both concrete behavior validation and comprehensive input coverage.

### Unit Testing Focus Areas

- **Component Integration**: Test interactions between agents and orchestrator
- **Platform Constraints**: Verify character limits and format requirements
- **Error Conditions**: Test failure scenarios and recovery mechanisms
- **Edge Cases**: Handle empty inputs, extreme content lengths, special characters

### Property-Based Testing Configuration

- **Testing Library**: Use fast-check for TypeScript/JavaScript implementation
- **Test Iterations**: Minimum 100 iterations per property test
- **Test Tagging**: Each property test tagged with format: **Feature: ideaflow-ai, Property {number}: {property_text}**
- **Coverage**: Each correctness property implemented as single property-based test

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Topic Input Validation
*For any* input string, the system should accept valid topics and reject invalid ones (empty, whitespace-only, or malformed inputs) with appropriate error messages.
**Validates: Requirements 1.1, 1.2**

### Property 2: Topic Storage and Retrieval Consistency
*For any* valid topic that is accepted and stored, retrieving it should return the exact same topic value for use in subsequent content generation.
**Validates: Requirements 1.3**

### Property 3: Workflow Progression Trigger
*For any* accepted topic, the system should automatically initiate the research phase without requiring additional user input.
**Validates: Requirements 1.4**

### Property 4: Research Generation Completeness
*For any* valid topic input, the research phase should produce relevant information and generate multiple distinct content angles.
**Validates: Requirements 2.1, 2.2**

### Property 5: Content Angle Management
*For any* set of generated content angles, users should be able to select, modify, or add custom angles, and the system should preserve these choices accurately.
**Validates: Requirements 2.3, 2.4, 2.5**

### Property 6: Long-form Content Generation Pipeline
*For any* selected content angle, the system should generate a structured outline, create a detailed draft from that outline, and present it for human review.
**Validates: Requirements 3.1, 3.2, 3.3**

### Property 7: Content Editing Preservation
*For any* long-form content and any set of edit instructions, applying the edits should result in content that incorporates all requested changes while maintaining structural integrity.
**Validates: Requirements 3.4**

### Property 8: Central Source Consistency
*For any* long-form content that serves as the central source, all platform transformations should derive from this same source and reflect its core message and tone.
**Validates: Requirements 3.5**

### Property 9: Platform-Specific Transformation Compliance
*For any* long-form content and any target platform (LinkedIn, Instagram, Facebook, Reddit, Substack, X), the transformation should produce content that adheres to platform-specific character limits, formatting requirements, and etiquette norms.
**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 9.6**

### Property 10: Cross-Platform Tone Consistency
*For any* long-form content with a defined tone, all platform transformations should maintain consistent tone and voice across all formats.
**Validates: Requirements 4.8, 10.1, 10.2, 10.3**

### Property 11: Visual Content Generation Completeness
*For any* long-form content, requesting visual content should generate appropriate image prompts for all three required aspect ratios (1:1, 16:9, 9:16) based on the content themes.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4**

### Property 12: Audio Content Adaptation Accuracy
*For any* long-form content, generating audio scripts (podcast or video) should produce content adapted for spoken delivery while preserving all key information and main points from the original.
**Validates: Requirements 6.1, 6.2, 6.3**

### Property 13: Human-in-the-Loop Enforcement
*For any* content generation step in the workflow, the system should require explicit human review and approval before proceeding to the next stage.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5**

### Property 14: Ethical Content Validation
*For any* generated content, the system should validate against ethical guidelines and reject content containing clickbait, misinformation, or deceptive elements, providing alternative suggestions when violations are detected.
**Validates: Requirements 9.1, 9.2, 9.3, 9.4, 9.5**

### Property 15: Distribution Plan Generation
*For any* complete content set (long-form plus platform formats), the system should generate a distribution plan containing platform recommendations, timing suggestions, and posting sequences.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4**

### Property 16: Content Storage and Management Round-trip
*For any* content created and stored in the system, it should be retrievable by the same user, organized properly by topic and date, and maintain version history for all edits.
**Validates: Requirements 12.1, 12.2, 12.3, 12.4, 12.5**

### Property 17: Review Interface Presentation
*For any* generated content (text, visual prompts, audio scripts, distribution plans), the system should present it through the human review interface with clear editing and approval options.
**Validates: Requirements 5.5, 6.4, 7.5**