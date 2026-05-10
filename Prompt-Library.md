# AI Powered Interview Coach - Development Prompt

## Project Overview
Build an interactive chatbot application for interview preparation with voice and text support, specialized for Power Platform and Copilot Studio Developer interviews.

## Project Type
- **Application Type**: React TypeScript Web Application
- **Framework**: React 18 + Vite
- **Styling**: Tailwind CSS
- **Specialization**: Power Platform + Copilot Studio Developer Interviews
- **Deployment**: Static web application (no backend required)

---

## Core Features

### 1. Chat Interface
- Text-based chat with AI coach
- Voice input (Speech-to-Text) support
- Voice output (Text-to-Speech) for coach responses
- Message history display
- Auto-speaking of coach responses
- Responsive design for desktop and mobile

### 2. Interview Mode
- **Structured Interview Session**: 8 professional questions
- **Question Categories**: Technical, Behavioral, Situational, Power Platform, Copilot Studio
- **Question Difficulty Levels**: Beginner, Intermediate, Advanced
- **Progress Tracking**: Visual progress bar showing interview completion
- **Voice Support**: Speak or type answers
- **Example Answers**: Provided after each question
- **Real-time Analysis**: Bot analyzes answers against key points
- **Feedback System**: Scoring, strengths, areas for improvement, recommendations

### 3. Download & Export Features
- **Individual Question Analysis**: Download analysis for each question including:
  - Question asked
  - User's answer
  - Bot's analysis
  - Example answer
  - Key points to cover
- **Full Session Summary**: Download comprehensive report with:
  - Session details (date, duration, candidate info)
  - Overall and detailed performance scores
  - All Q&A pairs with analyses
  - Strengths and areas for improvement
  - Recommendations for future preparation

### 4. Web Resource Integration
- **Public API Integration**: DuckDuckGo Instant Answer API
- **Knowledge Base**: Fetch interview tips and advice from web resources
- **Enhanced Responses**: Combine hardcoded coaching with web-sourced information
- **Advanced Scenarios**: Support for broader interview topics beyond hardcoded responses

---

## Tech Stack

### Frontend
- **Framework**: React 18
- **Language**: TypeScript
- **Build Tool**: Vite
- **CSS Framework**: Tailwind CSS
- **State Management**: React Hooks (useState, useEffect, useRef)

### APIs & Libraries
- **Web Speech API**: Browser-native speech recognition and synthesis
- **DuckDuckGo API**: For web-based knowledge base
- **Fetch API**: For HTTP requests

### Development Tools
- **Package Manager**: npm
- **Version Control**: Git
- **IDE**: VS Code
- **Type Checking**: TypeScript compiler (tsc)

---

## Project Structure

```
ai-interview-coach/
├── src/
│   ├── components/
│   │   ├── ChatInterface.tsx          # Main chat component
│   │   ├── InterviewerMode.tsx        # Interview session component
│   │   ├── MessageList.tsx            # Message display component
│   │   └── VoiceControls.tsx          # Voice I/O hook
│   ├── data/
│   │   └── interviewQuestions.ts      # Question database
│   ├── types/
│   │   ├── index.ts                   # General types
│   │   └── interview.ts               # Interview-specific types
│   ├── utils/
│   │   └── downloadUtils.ts           # Download and web resource functions
│   ├── App.tsx
│   ├── App.css
│   ├── main.tsx
│   └── index.css
├── index.html
├── vite.config.ts
├── tsconfig.json
├── tailwind.config.js
├── package.json
└── README.md
```

---

## Key Data Structures

### Interview Question
```typescript
interface InterviewQuestion {
  id: string;
  category: 'technical' | 'behavioral' | 'situational' | 'power-platform' | 'copilot-studio';
  difficulty: 'beginner' | 'intermediate' | 'advanced';
  question: string;
  expectedAnswer: string;
  keyPoints: string[];
  followUpQuestions?: string[];
}
```

### Interview Session
```typescript
interface InterviewSession {
  id: string;
  candidateName: string;
  role: string;
  startTime: Date;
  endTime?: Date;
  questions: InterviewQuestion[];
  answers: { questionId: string; answer: string; timestamp: Date }[];
  feedback?: InterviewFeedback;
  status: 'in-progress' | 'completed';
}
```

### Interview Feedback
```typescript
interface InterviewFeedback {
  overallScore: number;
  strengths: string[];
  areasForImprovement: string[];
  technicalProficiency: number;
  communicationSkills: number;
  problemSolving: number;
  recommendations: string[];
}
```

---

## Core Functionality

### 1. Chat Mode
- User types or speaks questions
- Coach generates contextual responses
- Responses are automatically spoken
- Web resources are fetched for advanced topics
- Message history is maintained

### 2. Interview Mode
- **Start Interview**: Display overview and start button
- **Question Flow**: Ask questions one by one
- **Answer Collection**: Accept text or voice input
- **Answer Analysis**: 
  - Check against key points
  - Calculate coverage score
  - Generate feedback
- **Example Provision**: Show ideal answer after user response
- **Progress Tracking**: Show progress bar and question counter
- **Session Completion**: Generate comprehensive feedback report
- **Download Options**: Allow users to export analyses and summaries

### 3. Voice Features
- **Speech Recognition**: Convert speech to text (Web Speech API)
- **Speech Synthesis**: Convert text to speech (Web Speech API)
- **Language**: English (en-US)
- **Continuous Mode**: Allows multi-word input
- **Status Indicators**: Show listening/speaking status

---

## Implementation Notes

### Answer Analysis Algorithm
1. Normalize both answer and key points to lowercase
2. Extract keywords from each key point (words > 3 chars)
3. Check if keywords appear in user's answer
4. Calculate coverage: (matching points / total points) × 100
5. Provide feedback based on score threshold
6. Suggest missing points for improvement

### Web Resource Fetching
- Use DuckDuckGo API (free, no authentication needed)
- Query: `{user_input} interview tips`
- Return AbstractText or Answer field if available
- Combine with coaching advice
- Handle API errors gracefully

### Download Implementation
- Create text blob from formatted content
- Generate timestamps for downloaded files
- Use blob URL and anchor tag for download
- Clean up resources after download

### Bug Fixes & Optimizations
- **State Synchronization**: Pass question index explicitly to avoid closure issues
- **Async Response Generation**: Handle async API calls in chat responses
- **Type Safety**: Explicit type annotations for all parameters
- **Performance**: Lazy loading of components and API calls

---

## Setup Instructions

### Prerequisites
- Node.js (v16+)
- npm (v7+)

### Installation
```bash
npm install
```

### Development
```bash
npm run dev
```

### Build
```bash
npm run build
```

### Preview
```bash
npm run preview
```

---

## Features Enhancement Pipeline

### Completed
- ✅ Voice input/output
- ✅ Chat interface
- ✅ Interview mode (8 questions)
- ✅ Answer analysis and feedback
- ✅ Question download functionality
- ✅ Full session summary export
- ✅ Web resource integration

### Future Enhancements
- 📋 Difficulty level selection
- 📋 Custom question sets
- 📋 Performance analytics dashboard
- 📋 Multi-language support
- 📋 Backend integration for user profiles
- 📋 AI-powered answer scoring
- 📋 Integration with popular interview platforms
- 📋 Mock interview scheduling
- 📋 Peer comparison analytics

---

## Deployment

### Static Hosting Options
- **Vercel**: `vercel deploy` or connect GitHub
- **Netlify**: `netlify deploy` or connect GitHub
- **GitHub Pages**: Push dist folder to gh-pages branch
- **AWS S3 + CloudFront**: Upload dist folder to S3

### Environment Variables
- No sensitive environment variables required currently
- Can add API keys for future integrations

---

## Testing Checklist

- [ ] Chat interface sends/receives messages
- [ ] Voice input captures speech correctly
- [ ] Voice output speaks responses clearly
- [ ] Interview mode displays questions sequentially
- [ ] Answer analysis calculates scores accurately
- [ ] Download buttons generate valid files
- [ ] Session summary includes all data
- [ ] Web API calls return data successfully
- [ ] Responsive design works on mobile
- [ ] No console errors or warnings

---

## Performance Targets

- Page load time: < 2 seconds
- Chat response time: < 2 seconds
- Voice recognition: Real-time
- Build size: < 200KB (gzipped)
- Interview initialization: < 1 second

---

## Accessibility & UX

- Keyboard navigation for all controls
- Voice controls for accessibility
- Clear button labels and descriptions
- Status indicators for user actions
- Responsive design (mobile, tablet, desktop)
- Color contrast compliance
- Focus management in modal dialogs

---

## Code Quality Standards

- TypeScript strict mode enabled
- ESLint configuration included
- Meaningful variable and function names
- Comments for complex logic
- Error handling for all API calls
- Proper state management patterns

---

## Support & Documentation

- Inline code comments for complex functions
- README with setup instructions
- DEVELOPMENT_PROMPT for future reference
- Type definitions for all interfaces
- Example answers for all interview questions

---

## Contact & Collaboration

- Repository: GitHub
- Specialization: Power Platform & Copilot Studio
- Target Users: Developers preparing for technical interviews
- Version: 1.0.0
- Last Updated: May 10, 2026
