# 구글 캘린더 작성 에이전트 서비스 계약서

## 1. 서비스 개요

### 1.1 서비스 명칭 및 목적
**서비스명**: CalendarAI - 지능형 구글 캘린더 작성 에이전트

**서비스 목적**: 
- 자연어 기반 대화형 인터페이스를 통해 사용자의 일정을 자동으로 분석하고 구글 캘린더에 등록하는 AI 에이전트 서비스
- 사용자의 일정 관리 시간을 최소화하고 효율성을 극대화

### 1.2 비즈니스 목표
- 일정 등록 시간을 기존 대비 70% 이상 단축
- 자연어 처리를 통한 직관적인 사용자 경험 제공
- 스마트한 일정 추천 및 충돌 방지
- 반복 일정 및 복잡한 패턴 일정의 자동화

### 1.3 타겟 사용자
- **개인 사용자**: 바쁜 일정을 효율적으로 관리하고자 하는 직장인, 프리랜서
- **소규모 팀**: 팀 미팅 및 협업 일정을 관리하는 스타트업, 소규모 기업
- **학생**: 수업, 과제, 시험 일정을 체계적으로 관리하고자 하는 대학생

### 1.4 핵심 기능
- 자연어 기반 일정 생성 (예: "다음 주 월요일 오후 3시에 팀 미팅 잡아줘")
- 일정 충돌 감지 및 대안 제시
- 반복 일정 자동 생성 (매주, 매월 등)
- 캘린더 조회 및 수정
- 다중 캘린더 지원
- 일정 요약 및 리마인더
- 스마트 시간대 제안 (참석자의 가용 시간 분석)

---

## 2. 시스템 아키텍처

### 2.1 전체 아키텍처 다이어그램

```mermaid
graph TB
    subgraph "Client Layer"
        WebApp[Web Application<br/>React + TypeScript]
        MobileApp[Mobile App<br/>Future]
    end
    
    subgraph "API Gateway Layer"
        Gateway[API Gateway<br/>NGINX]
    end
    
    subgraph "Application Layer"
        Backend[Backend API<br/>FastAPI + Python 3.11]
        Agent[AI Agent Service<br/>LangChain + GPT-4]
    end
    
    subgraph "Data Layer"
        PostgreSQL[(PostgreSQL 15<br/>User & Event Data)]
        Redis[(Redis 7<br/>Cache & Session)]
        VectorDB[(Pinecone<br/>Embedding Store)]
    end
    
    subgraph "External Services"
        GoogleAPI[Google Calendar API]
        OpenAI[OpenAI API<br/>GPT-4]
        GoogleAuth[Google OAuth 2.0]
    end
    
    WebApp --> Gateway
    MobileApp -.-> Gateway
    Gateway --> Backend
    Backend --> Agent
    Backend --> PostgreSQL
    Backend --> Redis
    Backend --> GoogleAPI
    Backend --> GoogleAuth
    Agent --> OpenAI
    Agent --> VectorDB
    Agent --> GoogleAPI
    
    style WebApp fill:#61dafb
    style Backend fill:#009688
    style Agent fill:#ff6b6b
    style PostgreSQL fill:#336791
    style Redis fill:#dc382d
```

### 2.2 컴포넌트 분류

#### Frontend
- **프레임워크**: React 18.2+ with TypeScript 5.0+
- **상태 관리**: Zustand 4.x
- **UI 라이브러리**: Material-UI (MUI) 5.x
- **HTTP 클라이언트**: Axios 1.x
- **빌드 도구**: Vite 5.x

#### Backend
- **프레임워크**: FastAPI 0.104+
- **언어**: Python 3.11+
- **ORM**: SQLAlchemy 2.0+
- **마이그레이션**: Alembic
- **비동기 작업**: Celery 5.x + Redis
- **인증**: OAuth 2.0 + JWT

#### AI Agent
- **프레임워크**: LangChain 0.1+
- **LLM**: OpenAI GPT-4-turbo
- **벡터 스토어**: Pinecone
- **Embedding**: OpenAI text-embedding-3-small

#### Infrastructure
- **컨테이너**: Docker 24+ & Docker Compose
- **웹 서버**: NGINX 1.24+
- **데이터베이스**: PostgreSQL 15+
- **캐시**: Redis 7+
- **모니터링**: Prometheus + Grafana
- **로깅**: ELK Stack (Elasticsearch, Logstash, Kibana)

### 2.3 데이터 흐름

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Agent
    participant GoogleAPI
    participant Database
    
    User->>Frontend: "다음 주 화요일 3시에 회의 잡아줘"
    Frontend->>Backend: POST /api/agent/chat
    Backend->>Agent: Process natural language
    Agent->>Agent: Parse intent & entities
    Agent->>Database: Check existing events
    Database-->>Agent: Return events
    Agent->>Agent: Detect conflicts
    Agent->>GoogleAPI: Create calendar event
    GoogleAPI-->>Agent: Event created
    Agent->>Database: Save event record
    Agent-->>Backend: Response with event details
    Backend-->>Frontend: JSON response
    Frontend-->>User: "화요일 오후 3시에 회의가 등록되었습니다"
```

---

## 3. 프론트엔드 명세

### 3.1 페이지 구조

```mermaid
graph LR
    Root[/] --> Login[/login]
    Root --> Dashboard[/dashboard]
    Dashboard --> Calendar[/calendar]
    Dashboard --> Chat[/chat]
    Dashboard --> Settings[/settings]
    Calendar --> EventDetail[/calendar/:eventId]
    Settings --> Profile[/settings/profile]
    Settings --> Integration[/settings/integration]
```

### 3.2 주요 페이지 및 기능

#### 3.2.1 로그인 페이지 (`/login`)
- Google OAuth 2.0 로그인 버튼
- 서비스 소개 및 주요 기능 설명
- 약관 동의

#### 3.2.2 대시보드 (`/dashboard`)
- 오늘의 일정 요약
- 주간 캘린더 뷰
- 빠른 일정 생성 버튼
- AI 에이전트 채팅 입력창

#### 3.2.3 채팅 인터페이스 (`/chat`)
**컴포넌트 구조**:
```
ChatPage
├── ChatHeader
├── MessageList
│   ├── UserMessage
│   ├── AgentMessage
│   └── EventCard
├── InputArea
│   ├── TextInput
│   └── SendButton
└── QuickActions
    ├── "오늘 일정 보기"
    ├── "다음 회의 잡기"
    └── "일정 취소하기"
```

**주요 기능**:
- 실시간 메시지 스트리밍
- 제안된 일정 미리보기 카드
- 일정 승인/거절 인터랙션
- 대화 히스토리 저장

#### 3.2.4 캘린더 뷰 (`/calendar`)
- 월간/주간/일간 뷰 전환
- 구글 캘린더와 동기화
- 이벤트 드래그 앤 드롭 수정
- 다중 캘린더 필터링

#### 3.2.5 설정 페이지 (`/settings`)
- 프로필 정보 수정
- 구글 캘린더 연동 관리
- 알림 설정
- 에이전트 동작 커스터마이징

### 3.3 상태 관리 구조

```typescript
// Zustand Store Structure
interface AppState {
  // User State
  user: {
    id: string;
    email: string;
    name: string;
    avatar: string;
    googleCalendarConnected: boolean;
  } | null;
  
  // Chat State
  chat: {
    messages: Message[];
    isLoading: boolean;
    error: string | null;
  };
  
  // Calendar State
  calendar: {
    events: CalendarEvent[];
    selectedDate: Date;
    view: 'month' | 'week' | 'day';
    filters: string[];
  };
  
  // Actions
  setUser: (user: User) => void;
  addMessage: (message: Message) => void;
  fetchEvents: (startDate: Date, endDate: Date) => Promise<void>;
  createEvent: (event: CreateEventInput) => Promise<void>;
}
```

### 3.4 API 통신 패턴

```typescript
// API Client Structure
class ApiClient {
  private axios: AxiosInstance;
  
  // Authentication
  async login(): Promise<AuthResponse>;
  async logout(): Promise<void>;
  async refreshToken(): Promise<string>;
  
  // Chat Agent
  async sendMessage(message: string): Promise<AgentResponse>;
  async getChatHistory(): Promise<Message[]>;
  
  // Calendar
  async getEvents(start: string, end: string): Promise<Event[]>;
  async createEvent(event: CreateEventDto): Promise<Event>;
  async updateEvent(id: string, event: UpdateEventDto): Promise<Event>;
  async deleteEvent(id: string): Promise<void>;
  
  // User
  async getUserProfile(): Promise<UserProfile>;
  async updateUserSettings(settings: UserSettings): Promise<void>;
}
```

---

## 4. 백엔드 명세

### 4.1 API 엔드포인트 구조

```
/api/v1
├── /auth
│   ├── POST   /login
│   ├── POST   /logout
│   ├── POST   /refresh
│   └── GET    /callback
├── /agent
│   ├── POST   /chat
│   ├── GET    /history
│   └── POST   /confirm-event
├── /events
│   ├── GET    /
│   ├── POST   /
│   ├── GET    /:id
│   ├── PUT    /:id
│   ├── DELETE /:id
│   └── GET    /conflicts
├── /calendars
│   ├── GET    /
│   ├── GET    /:id
│   └── POST   /sync
└── /users
    ├── GET    /me
    ├── PUT    /me
    └── GET    /settings
```

### 4.2 인증 및 권한

**인증 방식**: OAuth 2.0 (Google) + JWT

**인증 플로우**:
```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Google
    
    User->>Frontend: Click "Login with Google"
    Frontend->>Backend: GET /api/v1/auth/login
    Backend-->>Frontend: Redirect URL
    Frontend->>Google: Redirect to Google OAuth
    Google->>User: Show consent screen
    User->>Google: Approve
    Google->>Backend: GET /api/v1/auth/callback?code=...
    Backend->>Google: Exchange code for tokens
    Google-->>Backend: Access & Refresh tokens
    Backend->>Backend: Create user session
    Backend-->>Frontend: JWT token + User info
    Frontend->>Frontend: Store JWT in localStorage
```

**JWT 구조**:
```json
{
  "sub": "user_id_123",
  "email": "user@example.com",
  "name": "홍길동",
  "google_tokens": {
    "access_token": "encrypted_token",
    "refresh_token": "encrypted_token",
    "expires_at": 1698765432
  },
  "iat": 1698679032,
  "exp": 1698765432
}
```

### 4.3 데이터베이스 스키마

```sql
-- Users Table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    avatar_url TEXT,
    google_user_id VARCHAR(255) UNIQUE,
    google_access_token TEXT,
    google_refresh_token TEXT,
    token_expires_at TIMESTAMP WITH TIME ZONE,
    timezone VARCHAR(50) DEFAULT 'Asia/Seoul',
    preferences JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_login_at TIMESTAMP WITH TIME ZONE
);

-- Calendars Table
CREATE TABLE calendars (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    google_calendar_id VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    color VARCHAR(7),
    is_primary BOOLEAN DEFAULT FALSE,
    is_visible BOOLEAN DEFAULT TRUE,
    sync_enabled BOOLEAN DEFAULT TRUE,
    last_synced_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(user_id, google_calendar_id)
);

-- Events Table
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    calendar_id UUID NOT NULL REFERENCES calendars(id) ON DELETE CASCADE,
    google_event_id VARCHAR(255),
    title VARCHAR(500) NOT NULL,
    description TEXT,
    location VARCHAR(500),
    start_time TIMESTAMP WITH TIME ZONE NOT NULL,
    end_time TIMESTAMP WITH TIME ZONE NOT NULL,
    is_all_day BOOLEAN DEFAULT FALSE,
    recurrence_rule TEXT,
    status VARCHAR(50) DEFAULT 'confirmed',
    attendees JSONB DEFAULT '[]',
    reminders JSONB DEFAULT '[]',
    metadata JSONB DEFAULT '{}',
    created_by_agent BOOLEAN DEFAULT FALSE,
    agent_conversation_id UUID,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(calendar_id, google_event_id)
);

CREATE INDEX idx_events_calendar_id ON events(calendar_id);
CREATE INDEX idx_events_start_time ON events(start_time);
CREATE INDEX idx_events_end_time ON events(end_time);
CREATE INDEX idx_events_google_event_id ON events(google_event_id);

-- Chat Conversations Table
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(500),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Chat Messages Table
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL CHECK (role IN ('user', 'agent', 'system')),
    content TEXT NOT NULL,
    metadata JSONB DEFAULT '{}',
    created_event_id UUID REFERENCES events(id),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_messages_conversation_id ON messages(conversation_id);
CREATE INDEX idx_messages_created_at ON messages(created_at);

-- Agent Actions Log Table
CREATE TABLE agent_actions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    conversation_id UUID REFERENCES conversations(id) ON DELETE SET NULL,
    action_type VARCHAR(50) NOT NULL,
    action_data JSONB NOT NULL,
    result JSONB,
    status VARCHAR(50) DEFAULT 'pending',
    error_message TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    completed_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_agent_actions_user_id ON agent_actions(user_id);
CREATE INDEX idx_agent_actions_created_at ON agent_actions(created_at);
```

### 4.4 비즈니스 로직 레이어

```python
# Service Layer Structure

class AuthService:
    """인증 및 권한 관리"""
    async def initiate_google_oauth(self) -> str
    async def handle_oauth_callback(self, code: str) -> TokenResponse
    async def refresh_google_token(self, user_id: UUID) -> str
    async def validate_jwt(self, token: str) -> UserClaims

class CalendarService:
    """캘린더 및 이벤트 관리"""
    async def sync_calendars(self, user_id: UUID) -> List[Calendar]
    async def get_events(self, user_id: UUID, start: datetime, end: datetime) -> List[Event]
    async def create_event(self, user_id: UUID, event_data: CreateEventDto) -> Event
    async def update_event(self, user_id: UUID, event_id: UUID, event_data: UpdateEventDto) -> Event
    async def delete_event(self, user_id: UUID, event_id: UUID) -> None
    async def detect_conflicts(self, user_id: UUID, start: datetime, end: datetime) -> List[Event]

class GoogleCalendarAdapter:
    """Google Calendar API 통합"""
    async def get_calendars(self, access_token: str) -> List[GoogleCalendar]
    async def get_events(self, access_token: str, calendar_id: str, start: datetime, end: datetime) -> List[GoogleEvent]
    async def create_event(self, access_token: str, calendar_id: str, event: GoogleEventDto) -> GoogleEvent
    async def update_event(self, access_token: str, calendar_id: str, event_id: str, event: GoogleEventDto) -> GoogleEvent
    async def delete_event(self, access_token: str, calendar_id: str, event_id: str) -> None

class AgentService:
    """AI 에이전트 통합"""
    async def process_message(self, user_id: UUID, conversation_id: UUID, message: str) -> AgentResponse
    async def get_conversation_history(self, conversation_id: UUID) -> List[Message]
    async def confirm_action(self, user_id: UUID, action_id: UUID) -> ActionResult
```

---

## 5. AI 에이전트 명세

### 5.1 에이전트 아키텍처

```mermaid
graph TB
    Input[User Input] --> Parser[Intent Parser]
    Parser --> Router[Action Router]
    
    Router --> CreateEvent[Create Event Tool]
    Router --> UpdateEvent[Update Event Tool]
    Router --> DeleteEvent[Delete Event Tool]
    Router --> QueryEvent[Query Event Tool]
    Router --> SuggestTime[Suggest Time Tool]
    
    CreateEvent --> Validator[Event Validator]
    UpdateEvent --> Validator
    Validator --> ConflictChecker[Conflict Checker]
    
    ConflictChecker --> GoogleAPI[Google Calendar API]
    QueryEvent --> GoogleAPI
    
    GoogleAPI --> Response[Response Generator]
    Response --> Output[Formatted Output]
    
    Memory[(Conversation Memory)] -.-> Parser
    Memory -.-> Router
    Router -.-> Memory
```

### 5.2 에이전트 기능 및 도구

#### Tool 1: 일정 생성 (create_event)
**목적**: 자연어로부터 일정을 파싱하고 구글 캘린더에 생성

**입력 파라미터**:
```python
{
    "title": "회의 제목",
    "start_time": "2025-11-05T15:00:00+09:00",
    "end_time": "2025-11-05T16:00:00+09:00",
    "description": "회의 설명 (선택)",
    "location": "회의 장소 (선택)",
    "attendees": ["email1@example.com", "email2@example.com"],
    "reminders": [{"method": "email", "minutes": 30}]
}
```

**처리 로직**:
1. 시간 표현 파싱 (예: "다음 주 화요일", "내일 오후 3시")
2. 상대 시간을 절대 시간으로 변환
3. 기존 일정과 충돌 검사
4. 충돌 시 대안 시간 제안
5. 사용자 확인 후 생성

#### Tool 2: 일정 조회 (query_events)
**목적**: 특정 기간의 일정 조회 및 필터링

**파라미터**:
```python
{
    "start_date": "2025-11-01",
    "end_date": "2025-11-30",
    "keywords": ["회의", "미팅"],
    "calendars": ["primary", "work"]
}
```

#### Tool 3: 일정 수정 (update_event)
**목적**: 기존 일정 정보 수정

#### Tool 4: 일정 삭제 (delete_event)
**목적**: 일정 삭제

#### Tool 5: 스마트 시간 제안 (suggest_available_times)
**목적**: 참석자들의 공통 가능 시간 찾기

**로직**:
1. 모든 참석자의 캘린더 조회 (권한 있는 경우)
2. 공통 비어있는 시간대 계산
3. 근무 시간 내 시간대 우선
4. 선호 시간대 고려 (오전 vs 오후)

### 5.3 대화 흐름 설계

#### 시나리오 1: 단순 일정 생성
```
User: "내일 오후 3시에 팀 미팅 잡아줘"

Agent: 
  [내부 처리]
  1. Intent: create_event
  2. Entities: 
     - time: 2025-10-30T15:00:00
     - title: "팀 미팅"
  3. Check conflicts: None
  4. Create event

Agent: "✅ 일정이 등록되었습니다.
  
  📅 팀 미팅
  ⏰ 2025년 10월 30일 (수) 오후 3:00 - 4:00
  
  다른 도움이 필요하신가요?"
```

#### 시나리오 2: 충돌 감지 및 해결
```
User: "목요일 오후 2시에 클라이언트 미팅 잡아줘"

Agent:
  [내부 처리]
  1. Detect conflict with existing event
  2. Find alternative times

Agent: "⚠️ 목요일 오후 2시에 이미 '개발팀 회의'가 예정되어 있습니다.
  
  다음 시간은 어떠신가요?
  1️⃣ 목요일 오후 3:30 - 4:30
  2️⃣ 목요일 오후 5:00 - 6:00
  3️⃣ 금요일 오후 2:00 - 3:00
  
  번호를 선택하시거나 다른 시간을 말씀해주세요."

User: "1번으로 해줘"

Agent: "✅ 클라이언트 미팅이 목요일 오후 3:30에 등록되었습니다."
```

#### 시나리오 3: 복잡한 반복 일정
```
User: "매주 월요일 오전 10시에 주간 회의 잡아줘, 12월까지"

Agent:
  [내부 처리]
  1. Parse recurrence: WEEKLY, BYDAY=MO
  2. Calculate occurrences: ~8 events
  3. Check all dates for conflicts

Agent: "📋 매주 월요일 오전 10시 주간 회의를 확인했습니다.
  
  총 8회 (11월 4일 ~ 12월 23일)
  
  ⚠️ 11월 18일은 '경영진 미팅'과 겹칩니다.
  해당 날짜만 다른 시간으로 변경할까요?
  
  1️⃣ 네, 11월 18일은 오후 2시로 변경
  2️⃣ 아니요, 그대로 등록 (겹쳐도 괜찮음)
  3️⃣ 전체 취소"

User: "1번"

Agent: "✅ 주간 회의가 등록되었습니다.
  
  • 매주 월요일 10:00 AM (11/4 ~ 12/23)
  • 예외: 11/18은 2:00 PM"
```

### 5.4 프롬프트 엔지니어링

**시스템 프롬프트**:
```
You are CalendarAI, an intelligent assistant specialized in managing Google Calendar events.

Your capabilities:
- Parse natural language date/time expressions in Korean
- Create, update, and delete calendar events
- Detect scheduling conflicts and suggest alternatives
- Handle recurring events
- Provide smart time suggestions based on user's schedule

Guidelines:
1. Always confirm before creating/modifying events
2. Detect and warn about conflicts
3. Use emojis for better UX (📅 ⏰ ✅ ⚠️)
4. Be concise and actionable
5. Respect user's timezone (Asia/Seoul by default)
6. When ambiguous, ask clarifying questions

Output format:
- Use structured responses
- Provide clear options when needed
- Include event details in confirmations

Current date: {current_date}
User timezone: {user_timezone}
```

**Few-shot Examples**:
```python
EXAMPLES = [
    {
        "user": "다음 주 화요일 3시에 미팅",
        "agent": {
            "intent": "create_event",
            "entities": {
                "title": "미팅",
                "start": "2025-11-05T15:00:00+09:00",
                "end": "2025-11-05T16:00:00+09:00"
            }
        }
    },
    {
        "user": "내일 일정 알려줘",
        "agent": {
            "intent": "query_events",
            "entities": {
                "start_date": "2025-10-30",
                "end_date": "2025-10-30"
            }
        }
    }
]
```

### 5.5 에이전트 구현 코드 구조

```python
from langchain.agents import AgentExecutor, create_openai_functions_agent
from langchain.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.tools import Tool
from langchain_openai import ChatOpenAI

class CalendarAgent:
    def __init__(self, user_id: str, google_calendar_service, event_service):
        self.user_id = user_id
        self.google_calendar = google_calendar_service
        self.event_service = event_service
        self.llm = ChatOpenAI(model="gpt-4-turbo-preview", temperature=0)
        
        self.tools = [
            Tool(
                name="create_event",
                func=self._create_event,
                description="Create a new calendar event with title, start time, end time, and optional details"
            ),
            Tool(
                name="query_events",
                func=self._query_events,
                description="Query calendar events for a specific date range"
            ),
            Tool(
                name="update_event",
                func=self._update_event,
                description="Update an existing calendar event"
            ),
            Tool(
                name="delete_event",
                func=self._delete_event,
                description="Delete a calendar event"
            ),
            Tool(
                name="find_available_times",
                func=self._find_available_times,
                description="Find available time slots for scheduling"
            )
        ]
        
        self.agent = self._create_agent()
    
    def _create_agent(self):
        prompt = ChatPromptTemplate.from_messages([
            ("system", SYSTEM_PROMPT),
            MessagesPlaceholder(variable_name="chat_history"),
            ("user", "{input}"),
            MessagesPlaceholder(variable_name="agent_scratchpad")
        ])
        
        agent = create_openai_functions_agent(self.llm, self.tools, prompt)
        return AgentExecutor(agent=agent, tools=self.tools, verbose=True)
    
    async def process_message(self, message: str, chat_history: list) -> dict:
        result = await self.agent.ainvoke({
            "input": message,
            "chat_history": chat_history
        })
        return result
    
    async def _create_event(self, params: str) -> str:
        # Parse params and create event
        event_data = json.loads(params)
        
        # Check conflicts
        conflicts = await self.event_service.detect_conflicts(
            self.user_id,
            event_data['start_time'],
            event_data['end_time']
        )
        
        if conflicts:
            return json.dumps({
                "status": "conflict",
                "conflicts": conflicts,
                "message": "충돌하는 일정이 있습니다."
            })
        
        # Create event in Google Calendar
        event = await self.google_calendar.create_event(
            self.user_id,
            event_data
        )
        
        return json.dumps({
            "status": "success",
            "event": event,
            "message": "일정이 생성되었습니다."
        })
```

---

## 6. 데이터 모델 상세 명세

### 6.1 사용자 (User)

| 필드 | 타입 | 제약조건 | 설명 |
|------|------|----------|------|
| id | UUID | PRIMARY KEY | 사용자 고유 ID |
| email | VARCHAR(255) | UNIQUE, NOT NULL | 이메일 주소 |
| name | VARCHAR(255) | NOT NULL | 사용자 이름 |
| avatar_url | TEXT | NULL | 프로필 이미지 URL |
| google_user_id | VARCHAR(255) | UNIQUE | 구글 사용자 ID |
| google_access_token | TEXT | ENCRYPTED | 구글 액세스 토큰 (암호화) |
| google_refresh_token | TEXT | ENCRYPTED | 구글 리프레시 토큰 (암호화) |
| token_expires_at | TIMESTAMP | NULL | 토큰 만료 시각 |
| timezone | VARCHAR(50) | DEFAULT 'Asia/Seoul' | 사용자 시간대 |
| preferences | JSONB | DEFAULT '{}' | 사용자 설정 |
| created_at | TIMESTAMP | DEFAULT NOW() | 생성 시각 |
| updated_at | TIMESTAMP | DEFAULT NOW() | 수정 시각 |
| last_login_at | TIMESTAMP | NULL | 마지막 로그인 시각 |

**Preferences 구조**:
```json
{
  "language": "ko",
  "notification_enabled": true,
  "default_event_duration": 60,
  "work_hours": {
    "start": "09:00",
    "end": "18:00"
  },
  "default_reminders": [
    {"method": "email", "minutes": 30},
    {"method": "popup", "minutes": 10}
  ]
}
```

### 6.2 캘린더 (Calendar)

| 필드 | 타입 | 제약조건 | 설명 |
|------|------|----------|------|
| id | UUID | PRIMARY KEY | 캘린더 고유 ID |
| user_id | UUID | FOREIGN KEY, NOT NULL | 사용자 ID |
| google_calendar_id | VARCHAR(255) | NOT NULL | 구글 캘린더 ID |
| name | VARCHAR(255) | NOT NULL | 캘린더 이름 |
| color | VARCHAR(7) | NULL | 캘린더 색상 (HEX) |
| is_primary | BOOLEAN | DEFAULT FALSE | 기본 캘린더 여부 |
| is_visible | BOOLEAN | DEFAULT TRUE | 표시 여부 |
| sync_enabled | BOOLEAN | DEFAULT TRUE | 동기화 활성화 |
| last_synced_at | TIMESTAMP | NULL | 마지막 동기화 시각 |
| created_at | TIMESTAMP | DEFAULT NOW() | 생성 시각 |
| updated_at | TIMESTAMP | DEFAULT NOW() | 수정 시각 |

**인덱스**:
- UNIQUE (user_id, google_calendar_id)

### 6.3 이벤트 (Event)

| 필드 | 타입 | 제약조건 | 설명 |
|------|------|----------|------|
| id | UUID | PRIMARY KEY | 이벤트 고유 ID |
| calendar_id | UUID | FOREIGN KEY, NOT NULL | 캘린더 ID |
| google_event_id | VARCHAR(255) | NULL | 구글 이벤트 ID |
| title | VARCHAR(500) | NOT NULL | 이벤트 제목 |
| description | TEXT | NULL | 상세 설명 |
| location | VARCHAR(500) | NULL | 장소 |
| start_time | TIMESTAMP | NOT NULL | 시작 시각 |
| end_time | TIMESTAMP | NOT NULL | 종료 시각 |
| is_all_day | BOOLEAN | DEFAULT FALSE | 종일 이벤트 여부 |
| recurrence_rule | TEXT | NULL | 반복 규칙 (RRULE) |
| status | VARCHAR(50) | DEFAULT 'confirmed' | 상태 |
| attendees | JSONB | DEFAULT '[]' | 참석자 목록 |
| reminders | JSONB | DEFAULT '[]' | 알림 설정 |
| metadata | JSONB | DEFAULT '{}' | 추가 메타데이터 |
| created_by_agent | BOOLEAN | DEFAULT FALSE | AI 에이전트 생성 여부 |
| agent_conversation_id | UUID | NULL | 관련 대화 ID |
| created_at | TIMESTAMP | DEFAULT NOW() | 생성 시각 |
| updated_at | TIMESTAMP | DEFAULT NOW() | 수정 시각 |

**Validation Rules**:
- `end_time` > `start_time`
- `title` 길이: 1-500자
- `status` IN ('confirmed', 'tentative', 'cancelled')

**Attendees 구조**:
```json
[
  {
    "email": "attendee@example.com",
    "name": "참석자 이름",
    "response_status": "accepted",
    "optional": false
  }
]
```

**Reminders 구조**:
```json
[
  {
    "method": "email",
    "minutes": 30
  },
  {
    "method": "popup",
    "minutes": 10
  }
]
```

### 6.4 대화 (Conversation)

| 필드 | 타입 | 제약조건 | 설명 |
|------|------|----------|------|
| id | UUID | PRIMARY KEY | 대화 고유 ID |
| user_id | UUID | FOREIGN KEY, NOT NULL | 사용자 ID |
| title | VARCHAR(500) | NULL | 대화 제목 (자동 생성) |
| created_at | TIMESTAMP | DEFAULT NOW() | 생성 시각 |
| updated_at | TIMESTAMP | DEFAULT NOW() | 수정 시각 |

### 6.5 메시지 (Message)

| 필드 | 타입 | 제약조건 | 설명 |
|------|------|----------|------|
| id | UUID | PRIMARY KEY | 메시지 고유 ID |
| conversation_id | UUID | FOREIGN KEY, NOT NULL | 대화 ID |
| role | VARCHAR(20) | NOT NULL | 역할 (user/agent/system) |
| content | TEXT | NOT NULL | 메시지 내용 |
| metadata | JSONB | DEFAULT '{}' | 추가 메타데이터 |
| created_event_id | UUID | FOREIGN KEY, NULL | 생성된 이벤트 ID |
| created_at | TIMESTAMP | DEFAULT NOW() | 생성 시각 |

**Metadata 구조**:
```json
{
  "intent": "create_event",
  "entities": {
    "title": "팀 미팅",
    "start_time": "2025-11-05T15:00:00+09:00"
  },
  "confidence": 0.95
}
```

### 6.6 에이전트 액션 로그 (Agent Action)

| 필드 | 타입 | 제약조건 | 설명 |
|------|------|----------|------|
| id | UUID | PRIMARY KEY | 액션 고유 ID |
| user_id | UUID | FOREIGN KEY, NOT NULL | 사용자 ID |
| conversation_id | UUID | FOREIGN KEY, NULL | 대화 ID |
| action_type | VARCHAR(50) | NOT NULL | 액션 타입 |
| action_data | JSONB | NOT NULL | 액션 데이터 |
| result | JSONB | NULL | 실행 결과 |
| status | VARCHAR(50) | DEFAULT 'pending' | 상태 |
| error_message | TEXT | NULL | 에러 메시지 |
| created_at | TIMESTAMP | DEFAULT NOW() | 생성 시각 |
| completed_at | TIMESTAMP | NULL | 완료 시각 |

**Action Types**:
- `create_event`
- `update_event`
- `delete_event`
- `query_events`
- `suggest_times`

---

## 7. API 명세서

### 7.1 인증 API

#### POST /api/v1/auth/login
**설명**: Google OAuth 로그인 URL 생성

**Request**:
```http
POST /api/v1/auth/login
Content-Type: application/json

{}
```

**Response**:
```json
{
  "authorization_url": "https://accounts.google.com/o/oauth2/v2/auth?client_id=...",
  "state": "random_state_string"
}
```

#### GET /api/v1/auth/callback
**설명**: Google OAuth 콜백 처리

**Request**:
```http
GET /api/v1/auth/callback?code=AUTH_CODE&state=STATE
```

**Response**:
```json
{
  "access_token": "jwt_token_here",
  "token_type": "Bearer",
  "expires_in": 86400,
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "홍길동",
    "avatar_url": "https://..."
  }
}
```

#### POST /api/v1/auth/refresh
**설명**: JWT 토큰 갱신

**Request**:
```http
POST /api/v1/auth/refresh
Authorization: Bearer <expired_token>
```

**Response**:
```json
{
  "access_token": "new_jwt_token",
  "expires_in": 86400
}
```

### 7.2 에이전트 API

#### POST /api/v1/agent/chat
**설명**: AI 에이전트에게 메시지 전송

**Request**:
```http
POST /api/v1/agent/chat
Authorization: Bearer <token>
Content-Type: application/json

{
  "message": "다음 주 화요일 3시에 팀 미팅 잡아줘",
  "conversation_id": "uuid (optional)"
}
```

**Response**:
```json
{
  "conversation_id": "uuid",
  "message": {
    "id": "uuid",
    "role": "agent",
    "content": "✅ 일정이 등록되었습니다.\n\n📅 팀 미팅\n⏰ 2025년 11월 5일 (화) 오후 3:00 - 4:00",
    "created_at": "2025-10-29T10:30:00Z"
  },
  "created_event": {
    "id": "uuid",
    "title": "팀 미팅",
    "start_time": "2025-11-05T15:00:00+09:00",
    "end_time": "2025-11-05T16:00:00+09:00"
  },
  "requires_confirmation": false
}
```

**Error Response (충돌 발생)**:
```json
{
  "conversation_id": "uuid",
  "message": {
    "id": "uuid",
    "role": "agent",
    "content": "⚠️ 해당 시간에 이미 일정이 있습니다...",
    "created_at": "2025-10-29T10:30:00Z"
  },
  "conflicts": [
    {
      "id": "uuid",
      "title": "개발팀 회의",
      "start_time": "2025-11-05T15:00:00+09:00",
      "end_time": "2025-11-05T16:00:00+09:00"
    }
  ],
  "suggestions": [
    {
      "start_time": "2025-11-05T16:00:00+09:00",
      "end_time": "2025-11-05T17:00:00+09:00"
    }
  ],
  "requires_confirmation": true,
  "pending_action_id": "uuid"
}
```

#### GET /api/v1/agent/history
**설명**: 대화 히스토리 조회

**Request**:
```http
GET /api/v1/agent/history?conversation_id=uuid&limit=50
Authorization: Bearer <token>
```

**Response**:
```json
{
  "conversation_id": "uuid",
  "messages": [
    {
      "id": "uuid",
      "role": "user",
      "content": "오늘 일정 알려줘",
      "created_at": "2025-10-29T10:00:00Z"
    },
    {
      "id": "uuid",
      "role": "agent",
      "content": "오늘 일정은 다음과 같습니다...",
      "created_at": "2025-10-29T10:00:05Z"
    }
  ]
}
```

#### POST /api/v1/agent/confirm-action
**설명**: 보류 중인 액션 확인/실행

**Request**:
```http
POST /api/v1/agent/confirm-action
Authorization: Bearer <token>
Content-Type: application/json

{
  "action_id": "uuid",
  "confirmed": true,
  "selected_option": 1
}
```

**Response**:
```json
{
  "status": "completed",
  "created_event": {
    "id": "uuid",
    "title": "팀 미팅",
    "start_time": "2025-11-05T16:00:00+09:00",
    "end_time": "2025-11-05T17:00:00+09:00"
  }
}
```

### 7.3 이벤트 API

#### GET /api/v1/events
**설명**: 이벤트 목록 조회

**Request**:
```http
GET /api/v1/events?start=2025-11-01T00:00:00Z&end=2025-11-30T23:59:59Z&calendar_ids=uuid1,uuid2
Authorization: Bearer <token>
```

**Response**:
```json
{
  "events": [
    {
      "id": "uuid",
      "calendar_id": "uuid",
      "title": "팀 미팅",
      "description": "주간 팀 미팅",
      "location": "회의실 A",
      "start_time": "2025-11-05T15:00:00+09:00",
      "end_time": "2025-11-05T16:00:00+09:00",
      "is_all_day": false,
      "status": "confirmed",
      "attendees": [],
      "created_by_agent": true,
      "created_at": "2025-10-29T10:30:00Z",
      "updated_at": "2025-10-29T10:30:00Z"
    }
  ],
  "total": 15
}
```

#### POST /api/v1/events
**설명**: 새 이벤트 생성

**Request**:
```http
POST /api/v1/events
Authorization: Bearer <token>
Content-Type: application/json

{
  "calendar_id": "uuid",
  "title": "클라이언트 미팅",
  "description": "Q4 리뷰 미팅",
  "location": "스타벅스 강남점",
  "start_time": "2025-11-10T14:00:00+09:00",
  "end_time": "2025-11-10T15:30:00+09:00",
  "attendees": [
    {
      "email": "client@example.com",
      "name": "김클라이언트"
    }
  ],
  "reminders": [
    {
      "method": "email",
      "minutes": 60
    }
  ]
}
```

**Response**:
```json
{
  "id": "uuid",
  "calendar_id": "uuid",
  "google_event_id": "google_id",
  "title": "클라이언트 미팅",
  "start_time": "2025-11-10T14:00:00+09:00",
  "end_time": "2025-11-10T15:30:00+09:00",
  "created_at": "2025-10-29T11:00:00Z"
}
```

**Error Responses**:
```json
// 400 Bad Request - 잘못된 입력
{
  "error": "validation_error",
  "message": "종료 시간은 시작 시간보다 늦어야 합니다",
  "details": {
    "field": "end_time",
    "value": "2025-11-10T13:00:00+09:00"
  }
}

// 409 Conflict - 일정 충돌
{
  "error": "schedule_conflict",
  "message": "해당 시간에 이미 일정이 있습니다",
  "conflicts": [
    {
      "id": "uuid",
      "title": "기존 미팅",
      "start_time": "2025-11-10T14:00:00+09:00"
    }
  ]
}
```

#### PUT /api/v1/events/:id
**설명**: 이벤트 수정

**Request**:
```http
PUT /api/v1/events/uuid
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "클라이언트 미팅 (수정)",
  "start_time": "2025-11-10T15:00:00+09:00",
  "end_time": "2025-11-10T16:30:00+09:00"
}
```

**Response**:
```json
{
  "id": "uuid",
  "title": "클라이언트 미팅 (수정)",
  "start_time": "2025-11-10T15:00:00+09:00",
  "end_time": "2025-11-10T16:30:00+09:00",
  "updated_at": "2025-10-29T11:30:00Z"
}
```

#### DELETE /api/v1/events/:id
**설명**: 이벤트 삭제

**Request**:
```http
DELETE /api/v1/events/uuid
Authorization: Bearer <token>
```

**Response**:
```json
{
  "message": "이벤트가 삭제되었습니다",
  "deleted_event_id": "uuid"
}
```

#### GET /api/v1/events/conflicts
**설명**: 특정 시간대의 충돌 검사

**Request**:
```http
GET /api/v1/events/conflicts?start=2025-11-10T14:00:00Z&end=2025-11-10T15:00:00Z
Authorization: Bearer <token>
```

**Response**:
```json
{
  "has_conflicts": true,
  "conflicts": [
    {
      "id": "uuid",
      "title": "개발팀 회의",
      "start_time": "2025-11-10T14:00:00+09:00",
      "end_time": "2025-11-10T15:00:00+09:00"
    }
  ]
}
```

### 7.4 캘린더 API

#### GET /api/v1/calendars
**설명**: 사용자의 캘린더 목록 조회

**Request**:
```http
GET /api/v1/calendars
Authorization: Bearer <token>
```

**Response**:
```json
{
  "calendars": [
    {
      "id": "uuid",
      "google_calendar_id": "primary",
      "name": "내 캘린더",
      "color": "#1E88E5",
      "is_primary": true,
      "is_visible": true,
      "sync_enabled": true,
      "last_synced_at": "2025-10-29T11:00:00Z"
    },
    {
      "id": "uuid2",
      "google_calendar_id": "work@example.com",
      "name": "업무 캘린더",
      "color": "#F4511E",
      "is_primary": false,
      "is_visible": true,
      "sync_enabled": true,
      "last_synced_at": "2025-10-29T11:00:00Z"
    }
  ]
}
```

#### POST /api/v1/calendars/sync
**설명**: 구글 캘린더와 동기화

**Request**:
```http
POST /api/v1/calendars/sync
Authorization: Bearer <token>
Content-Type: application/json

{
  "calendar_ids": ["uuid1", "uuid2"],
  "force": false
}
```

**Response**:
```json
{
  "synced_calendars": 2,
  "new_events": 5,
  "updated_events": 3,
  "deleted_events": 1,
  "sync_completed_at": "2025-10-29T11:30:00Z"
}
```

### 7.5 사용자 API

#### GET /api/v1/users/me
**설명**: 현재 사용자 프로필 조회

**Request**:
```http
GET /api/v1/users/me
Authorization: Bearer <token>
```

**Response**:
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "name": "홍길동",
  "avatar_url": "https://...",
  "timezone": "Asia/Seoul",
  "preferences": {
    "language": "ko",
    "notification_enabled": true,
    "default_event_duration": 60
  },
  "google_calendar_connected": true,
  "created_at": "2025-10-01T00:00:00Z"
}
```

#### PUT /api/v1/users/me
**설명**: 사용자 프로필 수정

**Request**:
```http
PUT /api/v1/users/me
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "홍길동",
  "timezone": "Asia/Seoul",
  "preferences": {
    "language": "ko",
    "default_event_duration": 90
  }
}
```

**Response**:
```json
{
  "id": "uuid",
  "name": "홍길동",
  "timezone": "Asia/Seoul",
  "updated_at": "2025-10-29T12:00:00Z"
}
```

### 7.6 API 에러 코드

| HTTP Status | Error Code | 설명 |
|-------------|------------|------|
| 400 | `validation_error` | 요청 데이터 검증 실패 |
| 401 | `unauthorized` | 인증 실패 |
| 403 | `forbidden` | 권한 없음 |
| 404 | `not_found` | 리소스를 찾을 수 없음 |
| 409 | `schedule_conflict` | 일정 충돌 |
| 429 | `rate_limit_exceeded` | API 요청 한도 초과 |
| 500 | `internal_error` | 서버 내부 오류 |
| 503 | `service_unavailable` | 서비스 일시적 불가 |

### 7.7 Rate Limiting

**제한 규칙**:
- 인증된 사용자: 분당 60 요청
- 에이전트 채팅: 분당 20 요청
- 이벤트 생성: 분당 30 요청

**응답 헤더**:
```http
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1698679200
```

---

## 8. 비기능적 요구사항

### 8.1 성능 요구사항

#### 응답 시간
- API 응답 시간 (P95): < 500ms
- AI 에이전트 응답 (P95): < 3초
- 페이지 로딩 시간: < 2초
- 구글 캘린더 동기화: < 5초

#### 처리량
- 동시 접속자: 최소 1,000명
- 초당 API 요청 처리: 최소 100 RPS
- 데이터베이스 쿼리: 평균 < 50ms

#### 확장성
- 수평 확장 가능한 아키텍처
- 로드 밸런서를 통한 트래픽 분산
- 데이터베이스 읽기 복제본 지원
- 캐시 계층을 통한 부하 감소

### 8.2 보안 요구사항

#### 인증 및 권한
- OAuth 2.0 기반 인증
- JWT 토큰 유효기간: 24시간
- Refresh token rotation
- 비밀번호 저장 시 bcrypt 사용 (해시 라운드: 12)

#### 데이터 보호
- 전송 중 데이터: TLS 1.3
- 저장 데이터: AES-256 암호화
- 구글 액세스 토큰: 암호화 저장
- 민감 정보 로깅 금지

#### API 보안
- CORS 정책 설정
- SQL Injection 방어 (ORM 사용)
- XSS 방어 (입력 검증 및 sanitization)
- CSRF 토큰 사용
- Rate limiting

#### 규정 준수
- GDPR 준수 (데이터 삭제 권리)
- 개인정보 처리방침 명시
- 데이터 최소 수집 원칙

### 8.3 가용성 및 신뢰성

#### 가동률
- 목표 SLA: 99.5% (월 최대 다운타임 3.6시간)
- 계획된 유지보수: 매월 1회, 새벽 시간대

#### 백업
- 데이터베이스 백업: 매일 자동 백업
- 백업 보관 기간: 30일
- Point-in-time recovery 지원
- 백업 복구 테스트: 월 1회

#### 장애 복구
- RTO (Recovery Time Objective): < 4시간
- RPO (Recovery Point Objective): < 1시간
- 자동 장애 조치 (Failover)
- 헬스 체크 및 자동 재시작

### 8.4 모니터링 및 로깅

#### 모니터링 지표
- 시스템 메트릭: CPU, 메모리, 디스크, 네트워크
- 애플리케이션 메트릭: 응답 시간, 에러율, 처리량
- 비즈니스 메트릭: 일정 생성 수, 활성 사용자 수

#### 로깅
- 구조화된 JSON 로그
- 로그 레벨: DEBUG, INFO, WARNING, ERROR, CRITICAL
- 중앙화된 로그 수집 (ELK Stack)
- 로그 보관 기간: 90일

#### 알림
- 에러율 > 5%: 즉시 알림
- 응답 시간 > 2초: 경고
- 서버 다운: 긴급 알림
- 디스크 사용량 > 80%: 경고

### 8.5 확장성 및 유지보수

#### 코드 품질
- 단위 테스트 커버리지: > 80%
- 통합 테스트 필수
- 코드 리뷰 필수
- Linting 및 Formatting (Prettier, ESLint, Black)

#### 배포
- CI/CD 파이프라인 (GitHub Actions)
- Blue-Green 배포
- 자동 롤백 기능
- Canary 배포 지원

#### 문서화
- API 문서: OpenAPI (Swagger)
- 아키텍처 다이어그램
- 데이터베이스 스키마 문서
- 배포 가이드

### 8.6 사용성

#### 접근성
- WCAG 2.1 Level AA 준수
- 키보드 네비게이션 지원
- 스크린 리더 호환

#### 다국어 지원
- 한국어 (기본)
- 영어 (향후 지원)
- i18n 프레임워크 사용

#### 브라우저 지원
- Chrome (최신 2개 버전)
- Firefox (최신 2개 버전)
- Safari (최신 2개 버전)
- Edge (최신 2개 버전)

---

## 9. 테스트 요구사항

### 9.1 단위 테스트

**프론트엔드**:
```typescript
// Example: ChatInput.test.tsx
describe('ChatInput Component', () => {
  it('should send message when Enter is pressed', () => {
    // Test implementation
  });
  
  it('should not send empty messages', () => {
    // Test implementation
  });
});
```

**백엔드**:
```python
# Example: test_calendar_service.py
class TestCalendarService:
    async def test_create_event(self):
        # Test implementation
        pass
    
    async def test_detect_conflicts(self):
        # Test implementation
        pass
```

**커버리지 목표**: 80% 이상

### 9.2 통합 테스트

- API 엔드포인트 통합 테스트
- 구글 캘린더 API 통합 테스트 (Mock 사용)
- 데이터베이스 트랜잭션 테스트
- AI 에이전트 통합 테스트

### 9.3 E2E 테스트

**주요 시나리오**:
1. 사용자 로그인 → 일정 생성 → 확인
2. AI 채팅 → 일정 제안 → 승인 → 캘린더 확인
3. 일정 충돌 감지 → 대안 제시 → 선택
4. 반복 일정 생성 → 전체 조회

**도구**: Playwright / Cypress

### 9.4 성능 테스트

- 부하 테스트: 1,000 동시 사용자
- 스트레스 테스트: 점진적 부하 증가
- 지구력 테스트: 24시간 연속 운영

**도구**: Apache JMeter / k6

### 9.5 보안 테스트

- OWASP Top 10 취약점 점검
- SQL Injection 테스트
- XSS 테스트
- 인증/권한 우회 시도 테스트

---

## 10. 배포 및 운영

### 10.1 배포 아키텍처

```mermaid
graph TB
    subgraph "Production Environment"
        LB[Load Balancer<br/>NGINX]
        
        subgraph "Application Servers"
            App1[Backend Instance 1]
            App2[Backend Instance 2]
            App3[Backend Instance 3]
        end
        
        subgraph "Database Cluster"
            PG_Primary[(PostgreSQL<br/>Primary)]
            PG_Replica1[(PostgreSQL<br/>Replica 1)]
            PG_Replica2[(PostgreSQL<br/>Replica 2)]
        end
        
        subgraph "Cache Layer"
            Redis1[(Redis<br/>Master)]
            Redis2[(Redis<br/>Replica)]
        end
    end
    
    LB --> App1
    LB --> App2
    LB --> App3
    
    App1 --> PG_Primary
    App2 --> PG_Primary
    App3 --> PG_Primary
    
    App1 --> PG_Replica1
    App2 --> PG_Replica2
    
    App1 --> Redis1
    App2 --> Redis1
    App3 --> Redis1
    
    PG_Primary --> PG_Replica1
    PG_Primary --> PG_Replica2
    
    Redis1 --> Redis2
```

### 10.2 CI/CD 파이프라인

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: |
          npm test
          pytest

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker images
        run: |
          docker build -t calendarai-backend:${{ github.sha }} ./backend
          docker build -t calendarai-frontend:${{ github.sha }} ./frontend

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: |
          # Blue-Green deployment script
          ./deploy.sh
```

### 10.3 환경 변수

```bash
# Backend Environment Variables
DATABASE_URL=postgresql://user:pass@localhost:5432/calendarai
REDIS_URL=redis://localhost:6379/0
GOOGLE_CLIENT_ID=xxx
GOOGLE_CLIENT_SECRET=xxx
OPENAI_API_KEY=xxx
JWT_SECRET=xxx
ENVIRONMENT=production

# Frontend Environment Variables
VITE_API_URL=https://api.calendarai.com
VITE_GOOGLE_CLIENT_ID=xxx
```

### 10.4 모니터링 대시보드

**Grafana 대시보드**:
- 시스템 리소스 사용률
- API 응답 시간 (P50, P95, P99)
- 에러율 및 에러 로그
- 활성 사용자 수
- 일정 생성 수 (시간별, 일별)
- AI 에이전트 성공률

---

## 11. 향후 개발 로드맵

### Phase 1 (MVP - 3개월)
- [x] 사용자 인증 (Google OAuth)
- [x] 기본 캘린더 뷰
- [x] AI 에이전트 (일정 생성)
- [x] 구글 캘린더 동기화

### Phase 2 (고도화 - 3개월)
- [ ] 일정 충돌 감지 및 해결
- [ ] 반복 일정 지원
- [ ] 다중 캘린더 관리
- [ ] 모바일 반응형 UI

### Phase 3 (고급 기능 - 3개월)
- [ ] 스마트 시간 제안
- [ ] 팀 협업 기능
- [ ] 이메일 통합 (Gmail)
- [ ] 음성 입력 지원

### Phase 4 (확장 - 3개월)
- [ ] 모바일 앱 (React Native)
- [ ] 다국어 지원 (영어, 일본어)
- [ ] 프리미엄 플랜
- [ ] 분석 및 인사이트

---

## 12. 프로젝트 제약사항 및 가정

### 12.1 기술적 제약사항
- OpenAI API 비용: 월 $1,000 예산
- 구글 캘린더 API: 일일 1,000,000 쿼리 제한
- 서버 리소스: 초기 AWS t3.medium × 2

### 12.2 가정
- 사용자는 Google 계정을 보유하고 있음
- 사용자의 주요 사용 시간대는 Asia/Seoul
- 평균 사용자당 일일 일정 생성: 5개
- 평균 사용자당 보유 캘린더: 2-3개

### 12.3 의존성
- Google Calendar API 가용성
- OpenAI API 가용성 및 안정성
- PostgreSQL 데이터베이스 성능

---

## 13. 성공 지표 (KPI)

### 13.1 비즈니스 지표
- **월간 활성 사용자 (MAU)**: 1,000명 (3개월 후)
- **일일 활성 사용자 (DAU)**: 300명
- **사용자 유지율**: 60% (30일)
- **평균 세션 시간**: 5분

### 13.2 기술 지표
- **시스템 가동률**: 99.5%
- **평균 응답 시간**: < 500ms
- **에러율**: < 1%
- **AI 에이전트 성공률**: > 90%

### 13.3 사용자 만족도
- **NPS (Net Promoter Score)**: > 50
- **사용자 피드백 평균 평점**: > 4.0/5.0
- **일정 생성 시간 단축률**: 70%

---

## 14. 리스크 관리

| 리스크 | 확률 | 영향도 | 대응 전략 |
|--------|------|--------|-----------|
| OpenAI API 비용 초과 | 중 | 고 | 캐싱, 프롬프트 최적화, 대체 LLM 고려 |
| 구글 API 할당량 초과 | 저 | 고 | 배치 처리, 효율적인 동기화 |
| 데이터베이스 성능 저하 | 중 | 중 | 인덱싱, 쿼리 최적화, 읽기 복제본 |
| 보안 침해 | 저 | 고 | 정기 보안 감사, 침투 테스트 |
| 사용자 채택률 저조 | 중 | 고 | UX 개선, 마케팅 강화 |

---

## 15. 용어 정의

- **일정 (Event)**: 캘린더에 등록되는 개별 일정 항목
- **반복 일정 (Recurring Event)**: 정기적으로 반복되는 일정
- **충돌 (Conflict)**: 시간이 겹치는 두 개 이상의 일정
- **동기화 (Sync)**: 로컬 데이터와 구글 캘린더 데이터의 일치
- **에이전트 (Agent)**: AI 기반 대화형 어시스턴트
- **인텐트 (Intent)**: 사용자 발화의 의도 (생성, 조회, 수정, 삭제 등)
- **엔티티 (Entity)**: 인텐트에서 추출한 구체적 정보 (시간, 제목 등)

---

## 16. 참고 문서

### 외부 API 문서
- [Google Calendar API](https://developers.google.com/calendar/api)
- [OpenAI API](https://platform.openai.com/docs)
- [LangChain Documentation](https://python.langchain.com/)

### 기술 스택 문서
- [FastAPI](https://fastapi.tiangolo.com/)
- [React](https://react.dev/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Redis](https://redis.io/documentation)

---

## 문서 버전

- **버전**: 1.0.0
- **작성일**: 2025-10-29
- **작성자**: CalendarAI Development Team
- **검토자**: -
- **승인자**: -

---

## 변경 이력

| 날짜 | 버전 | 변경 내용 | 작성자 |
|------|------|-----------|--------|
| 2025-10-29 | 1.0.0 | 초기 문서 작성 | System |

---

**문서 끝**
