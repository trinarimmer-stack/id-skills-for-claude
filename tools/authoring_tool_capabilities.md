# Instructional Design Skill: Authoring Tool
Capabilities and Constraints

## Overview
Knowing what your authoring tool can and cannot do 
is essential for designing learning experiences 
that are technically feasible — not just 
instructionally sound. This skill helps Claude 
understand the capabilities, constraints, and 
ideal use cases of the most widely used 
e-learning authoring tools, so design 
recommendations stay grounded in what's 
actually buildable.

> **Note on currency:** Authoring tool capabilities 
> change with software updates. This file reflects 
> features as of late 2026, including Articulate's 
> September 2026 platform update (Articulate 360 AI, 
> Nova, and Frontline). AI features in particular 
> are changing quickly, and many launch in beta. 
> Always check the tool's release notes for 
> recent additions.

---

## How to Use This File

When asking Claude for design help, specify 
your authoring tool upfront:

> *"I'm building this in Storyline 360. 
> What interaction types would work 
> for this scenario?"*

Claude will then tailor recommendations 
to what's technically achievable in 
your specific environment.

---

## Articulate 360 AI: The September 2026 Platform Update

### What Changed
At Articuland in September 2026, Articulate 
split its platform into two products, 
both powered by a shared AI agent:

- **Articulate 360 AI** — the subscription 
  for L&D teams. It includes the tools 
  IDs already know (Rise, Storyline, 
  Review, and Reach) plus AI generation, 
  AI Tutor, analytics, and integrations. 
  Sold as seats.
- **Frontline** — a separate, AI-native 
  product for people who build training 
  outside L&D: sales and customer success 
  enablement, support managers, frontline 
  trainers, IT leaders, and SMEs. 
  Sold on credits, with no authoring 
  seat required. (See the Frontline 
  section below.)
- **Nova** — the AI agent built into 
  both products. It carries forward 
  the earlier AI Assistant features and 
  runs the newer, heavier workflows.

### Two Kinds of AI: Author-Facing vs. Learner-Facing
Keep these separate when giving design advice:

- **AI Assistant / Nova (for authors)** — 
  helps the designer build: drafting 
  courses from prompts or source files, 
  writing and editing text, generating 
  quizzes, images, audio, and 
  (in Storyline) JavaScript.
- **AI Tutor (for learners)** — a 
  course-aware chatbot learners use 
  inside the training. It shipped first 
  in Rise and is hidden automatically 
  during quizzes. Learner-facing AI 
  changes the learning experience itself, 
  so it is a design decision, not just 
  a production shortcut.

### Nova's Advanced Capabilities (Credit-Based)
Core AI assistance is included with an 
Articulate 360 AI seat. Nova's heavier 
features draw on credits:
- **AI avatar videos** — on-screen presenters 
  and interactive characters generated 
  from an image or script
- **Multi-format translation** — into 80+ 
  languages, keeping formatting and 
  brand terminology
- **Training kit generation** — a connected 
  set of assets built from one goal and 
  source material (mainly a Frontline feature)

Eligible accounts received launch credits 
(20,000 per user, up to 100,000 per 
subscription), and more can be purchased. 
When a design calls for avatars or 
translation at scale, flag credit cost 
as a real project constraint.

### Enterprise Integrations
- **Source:** pull content from Google Drive 
  and OneDrive
- **Create:** start training creation from 
  Claude, ChatGPT, or Microsoft Copilot
- **Publish:** one-click publishing to 
  Thinkific, or Connected Packages that 
  keep content in any LMS in sync 
  when it's updated

### What This Means for Design Advice
- "Articulate 360" in a designer's request 
  now usually means Articulate 360 AI. 
  Ask which product and license they have 
  before assuming AI features or credits 
  are available — some organizations 
  turn AI off for governance reasons.
- AI-generated drafts still need an ID's 
  judgment: objectives, alignment, 
  accuracy, and SME review don't 
  come from the generator.
- Avatar video and auto-translation 
  lower production cost, but they 
  don't replace cultural review or 
  accessibility checks (captions, 
  transcripts, translated alt text).

---

## Articulate Storyline 360

### What It Is
Storyline 360 is a slide-based e-learning 
authoring tool that gives designers 
significant control over layout, 
interactions, animation, and branching. 
It is the most widely used professional 
e-learning authoring tool in the industry.

### Publishing Formats
- HTML5 (primary — all modern browsers)
- SCORM 1.2
- SCORM 2004 (all editions)
- xAPI (Tin Can)
- AICC
- LMS-agnostic web output
- Video (MP4) — limited interactivity

### Natively Supported Interaction Types
These interactions can be built without 
custom code:

**Assessment and knowledge check:**
- Multiple choice (single and multi-select)
- True/false
- Fill in the blank
- Matching (drag and drop, drop-down)
- Sequence/ordering
- Hotspot (click on image)
- Numeric entry
- Short answer (text entry, unscored)
- Likert scale

**Scenario and decision-making:**
- Branching scenarios (slide-level branching)
- Branching via result slides
- Variables-driven conditional branching
- Layered content reveals
- Drag and drop (freeform)
- Pick one / pick many (freeform)

**Navigation and structure:**
- Custom navigation (lock, free, restricted)
- Menu/table of contents (show/hide)
- Lightbox slides
- Slide layers (show/hide on trigger)
- Scene-based organization

**Media and engagement:**
- Embedded video (mp4, YouTube, Vimeo)
- Audio narration per slide/layer
- Animated characters (Storyline assets)
- Screen recording (basic)
- Animated entrance/exit effects
- 360° image viewer (basic)

### Review and Feedback
Articulate Review 360 is a companion 
review tool included with Articulate 360 
subscriptions. Designers publish a 
shareable review link; stakeholders 
and SMEs can leave timestamped, 
contextual comments directly on slides 
or course content without needing 
an Articulate account.

Key features:
- Timestamped comments on specific slides 
  or interactions
- Threaded discussion per comment
- Mark comments as resolved
- Version history — reviewers can 
  compare current version to previous
- No stakeholder login required — 
  review via shareable link
- Works with both Storyline and Rise output

### AI in Storyline (Author-Facing)
Storyline includes AI Assistant, now 
part of Nova in Articulate 360 AI. 
It helps authors:
- Draft and edit slide text
- Generate quiz questions
- Generate and edit images
- Generate text-to-speech narration 
  and sound effects
- Sync slide elements to audio
- Write JavaScript (including 
  entrance animations) from a prompt
- Experiment with AI chat features 
  (labeled experimental as of mid-2026)

AI-written JavaScript lowers the barrier 
to custom code, but it still needs 
testing — especially for accessibility 
and LMS behavior.

### What Requires JavaScript/Custom Code
These features are possible but require 
custom development:

- Complex variable logic beyond basic 
  true/false or numeric
- Pulling or pushing data to external systems
- Dynamic text population from external sources
- Custom question types beyond native formats
- Sophisticated scoring algorithms
- Real-time feedback based on multiple 
  cumulative variables
- Accessible custom interactions 
  (often requires JS to fix tab order)

### What Is Not Possible in Storyline
- **Learner-facing AI** — Storyline has 
  AI tools for authors, but no built-in 
  AI response or adaptive learning engine 
  for learners. AI Tutor launched in Rise, 
  not Storyline (it was a frequently 
  requested addition as of late 2026). 
  A Storyline block inside a Rise course 
  doesn't add AI Tutor to the Storyline 
  interaction itself.
- **Real-time collaborative authoring** — 
  one author at a time per file
- **Responsive/fluid layout** — 
  Storyline uses fixed canvas sizes; 
  mobile scaling is approximate, 
  not truly responsive
- **Native form submission to external databases** 
  without custom API work
- **True adaptive learning paths** 
  without significant custom variable logic
- **Native video creation or editing**
- **360° video** — Storyline supports 
  basic 360° image viewing but does not 
  support interactive 360° video; 
  this was a frequent feature request 
  and remains unsupported as of 2026
- **Offline mobile app delivery** 
  without third-party tools

### Accessibility in Storyline
- Tab order: customizable per slide
- Alt text: supported for all media
- Closed captions: supported (via SRT files 
  or manual entry)
- Focus indicators: visible but limited 
  customization
- Screen reader support: partial — 
  complex interactions often require 
  manual accessibility remediation
- Color contrast: designer's responsibility — 
  no built-in checker
- Keyboard navigation: supported for 
  standard interactions; custom interactions 
  may require JS fixes

### Storyline's Sweet Spot
Storyline excels at:
- Branching scenarios with multiple 
  decision points
- Custom-designed, pixel-precise screens
- Complex variable-driven interactions
- Simulations (software, process)
- Courses requiring unique visual design 
  that breaks from templates
- High-fidelity interactive assessments

### Storyline's Limitations to Design Around
- **Mobile experience** — fixed canvas 
  doesn't adapt gracefully to small screens; 
  design for desktop first or use Rise 
  for mobile-priority content
- **Collaboration** — not suited to 
  multi-author simultaneous editing
- **Speed** — high-fidelity Storyline 
  courses take longer to build than 
  template-based tools
- **File size** — complex courses with 
  rich media can produce large files 
  that load slowly on slow connections

---

## Articulate Rise 360

### What It Is
Rise 360 is a browser-based, 
responsive e-learning authoring tool 
built on pre-designed block templates. 
It produces courses that are inherently 
mobile-responsive and visually consistent. 
Rise trades Storyline's design flexibility 
for speed, consistency, and accessibility.

### Publishing Formats
- HTML5 (responsive, all modern browsers)
- SCORM 1.2
- SCORM 2004
- xAPI (Tin Can)
- PDF (limited — for reference only)
- Shareable link (no LMS required)
- Embed (iframe)

### Natively Supported Interaction Types

**Content blocks (non-interactive):**
- Text (paragraph, bulleted, numbered)
- Image (single, gallery, full-width)
- Video (embedded or uploaded)
- Audio
- Quote
- Divider/spacer
- Accordion
- Tabs
- Labeled graphic (hotspot image)
- Process (linear steps)
- Timeline
- Sorting activity (basic categorization)
- Flashcards
- Button (link or scroll)

**Interactive blocks:**
- Knowledge check (multiple choice, 
  multiple select, fill in the blank, 
  matching, reorder, hotspot)
- Quiz (graded, with pass/fail and 
  result feedback)
- Scenario block (built-in branching 
  scenario template)
- Storyline block (embed a Storyline 
  interaction directly into Rise)
- Continue block (requires interaction 
  before advancing)

### The Storyline Block: Rise's Power Move
The most important thing to know about 
Rise's capabilities: **anything Rise 
can't do natively, Storyline can do 
inside Rise via a Storyline block.**

This means:
- Complex branching → build in Storyline, 
  embed in Rise
- Custom interactions → build in Storyline, 
  embed in Rise
- Simulations → build in Storyline, 
  embed in Rise

The hybrid Rise + Storyline approach 
gives designers the best of both tools: 
Rise's speed, responsiveness, and 
visual consistency for content delivery; 
Storyline's power for complex interactions.

### Review and Feedback
Rise 360 uses the same Articulate Review 360 
tool as Storyline — included with all 
Articulate 360 subscriptions.

Key features:
- Shareable review link — 
  no stakeholder account required
- Contextual comments on specific 
  lessons or blocks
- Threaded comment discussion
- Mark comments as resolved
- Version history and comparison
- Works seamlessly with both 
  Rise and Storyline output

### AI in Rise
**For authors (AI Assistant / Nova):**
- Generate a full course draft from 
  a prompt or source material, 
  including AI-generated images
- Add a final quiz lesson to an 
  AI-generated draft (beta)
- Write, edit, and convert content 
  between block types
- Generate quizzes and knowledge checks
- AI avatar videos and multi-format 
  translation (credit-based)

**For learners (AI Tutor):**
- A course-aware chatbot learners open 
  inside the course
- Authors choose which courses use it
- Hidden automatically during quizzes
- Answers from text content, not video 
  (as of its 2026 release)
- Optimized for English at launch
- Some testers report it can draw on 
  general knowledge beyond the course, 
  so test it against your content 
  before launch — especially in 
  regulated or high-accuracy topics

**Design implications:**
- Decide on purpose whether to turn 
  AI Tutor on. It helps learners with 
  different skill levels, but it can 
  give answers the SME never reviewed.
- An AI-generated draft is a starting 
  structure, not a finished design. 
  Check objectives, sequencing, and 
  whether the block choices fit the 
  performance goal.

### What Requires Workarounds in Rise
- **Complex branching** — Rise's scenario 
  block supports basic branching; 
  anything more complex needs a 
  Storyline block
- **Custom visual design** — Rise templates 
  are highly constrained; brand 
  customization is limited to colors, 
  fonts, and cover images
- **Advanced scoring logic** — Rise quiz 
  scoring is straightforward; 
  complex weighted scoring requires 
  Storyline
- **Variable tracking across lessons** — 
  Rise doesn't support cross-lesson 
  variables natively

### What Is Not Possible in Rise
- **Pixel-precise layout control** — 
  Rise is block-based; you cannot 
  freely position elements on a canvas
- **Custom animations** — no entrance/exit 
  effects beyond block reveals
- **Complex conditional logic** — 
  no native variable system
- **Custom question types** — 
  limited to Rise's native question formats 
  without a Storyline block
- **Full custom branding** — 
  typography, layout structure, 
  and block styles are constrained 
  by Rise's template system
- **Hosted offline delivery** — 
  Rise requires an internet connection 
  for hosted/LMS delivery; however, 
  Rise courses exported as HTML5 
  can be added to a user's desktop 
  for local launch without a browser 
  or internet connection, making it 
  a viable option for low-bandwidth 
  environments

### Accessibility in Rise
Rise is the more accessible of the 
two Articulate tools by default:
- Inherently keyboard navigable
- Logical reading order maintained 
  automatically
- Alt text: supported for all images
- Closed captions: supported for video
- Color contrast: themes can be customized; 
  designer is responsible for contrast ratios
- Screen reader support: strong for 
  native Rise blocks; Storyline blocks 
  embedded in Rise inherit Storyline's 
  accessibility limitations

### Rise's Sweet Spot
Rise excels at:
- Mobile-first or mobile-critical content
- Fast development timelines
- Consistent visual design at scale
- Microlearning and reference content
- Onboarding and orientation courses
- Content that needs to be updated frequently
- Teams with varying design skill levels 
  (templates reduce quality variance)
- Low-bandwidth environments 
  (via HTML5 local launch)

### Rise's Limitations to Design Around
- **Interaction depth** — for anything 
  beyond basic knowledge checks and 
  simple branching, plan to embed 
  a Storyline block
- **Brand control** — if the organization 
  has strict visual identity requirements 
  that go beyond color and font, 
  Rise may not deliver
- **Complex assessment** — Rise quizzes 
  are functional but limited; 
  high-stakes assessments with 
  complex scoring belong in Storyline

---

## Articulate Frontline

### What It Is
Frontline is an AI-native training creation 
product, launched in September 2026, for 
people who build training but don't work 
in L&D: sales and customer success 
enablement, support managers, frontline 
trainers, IT leaders, and SMEs. 
It sits alongside Articulate 360 AI 
rather than replacing Rise or Storyline.

Instead of building a course block by 
block, a Frontline creator uploads source 
material (or describes what the team 
needs to know) and Nova generates a 
**training kit**: a connected set of 
assets on one topic.

### Kit Formats
- **Guides** — step-by-step instructions 
  for completing a task
- **Quick references** — must-know 
  essentials (job-aid style)
- **Interactive videos** — chaptered 
  recordings with checkpoints
- **Scenarios** — conversational practice; 
  creators can choose the experience, 
  from text-only to a character whose 
  expressions respond to the learner's 
  choices
- **Training decks** — shareable, 
  editable slides

Kits can also use AI avatar videos and 
translation into 80+ languages.

### How Updates Work
Frontline is built for content that 
changes often (pricing, product launches, 
process changes). Editing the source, 
or describing a change once, updates 
every asset in the kit. Shared links stay 
the same across versions, so learners 
don't need a new rollout.

### Distribution and Tracking
- Trackable links that work in the tools 
  teams already use
- Built-in analytics: completion, 
  engagement, and survey data
- AI Tutor for learners, with insights 
  for creators

Articulate's launch materials describe 
link-based sharing. Early testers report 
that kits can't yet be exported as 
SCORM or xAPI or opened for editing 
in Rise. If LMS tracking is a hard 
requirement, confirm the current 
options before recommending Frontline.

### Licensing and Collaboration
- Frontline runs on credits, with no 
  authoring seat. Kit generation, 
  avatars, and translation use credits.
- Frontline users and Articulate 360 AI 
  users can edit each other's training, 
  but Frontline content is limited to 
  Frontline features, even when an 
  L&D user edits it.
- Articulate positions Frontline as 
  applying the brand standards and 
  best practices L&D sets. Practitioners 
  have asked how enforceable that is — 
  for example, whether professional 
  review can be required before a kit 
  goes out. Treat governance as 
  something the organization has to 
  design, not something the tool 
  guarantees.

### Frontline's Sweet Spot
- Fast-changing operational knowledge: 
  sales enablement, product updates, 
  support procedures, IT rollouts
- Turning existing decks and documents 
  into structured training quickly
- Job aids and quick references 
  that live close to the work
- Teams with no ID support who would 
  otherwise "train" with a slide deck 
  or a Slack message

### Frontline's Limitations to Design Around
- **Not a substitute for needs analysis** — 
  Frontline converts the source it's given. 
  If the source is wrong, incomplete, or 
  the problem isn't a knowledge gap, 
  the kit will be too.
- **Limited design control** — creators 
  work inside generated formats, not 
  custom interactions. Complex branching, 
  simulations, and high-stakes assessment 
  still belong in Storyline or Rise.
- **Accuracy depends on review** — 
  generated scenarios and content still 
  need human and SME review.
- **Credit cost** — heavy use of avatars, 
  translation, and regeneration uses 
  credits; budget for it.
- **LMS integration** — see Distribution 
  above; verify before promising SCORM 
  or xAPI tracking.

### What Frontline Means for IDs
Frontline moves more training creation 
to people outside L&D. For an ID, 
that shifts the value of the role toward:
- Setting the standards, templates, and 
  review steps Frontline creators follow
- Deciding which topics are fine for 
  self-serve kits and which need a 
  designed learning experience
- Coaching SMEs and enablement leads on 
  what good training looks like
- Auditing kits for accuracy, accessibility, 
  and whether they change performance

When a designer asks Claude about Frontline, 
Claude should help them think through 
that governance and triage role, 
not only how to use the tool.

---

## Trivantis Lectora Suite

### The Trivantis Product Family

Trivantis offers three distinct products.
Understanding which one is in use matters
because their capabilities, licensing,
and delivery contexts differ significantly.

**Lectora Desktop**
The original, installed Windows application.
Slide-based authoring with the most
granular control over accessibility,
SCORM output, and conditional logic.
Preferred in organizations with strict
IT governance, air-gapped environments,
or legacy LMS infrastructure that requires
predictable SCORM behavior. Not cloud-based —
projects live on the author's machine or
a shared network drive.

**Lectora Online**
The cloud-based version of Lectora.
Functionally similar to Lectora Desktop
but accessed via browser, with the addition
of real-time multi-author collaboration
and responsive design output. The version
most commonly referenced in current job
postings and vendor documentation.
Where "Lectora" is mentioned without
qualification in this file, Lectora Online
is the primary reference unless otherwise noted.

**CenarioVR**
Trivantis's 360° video and virtual reality
authoring tool. Allows designers to create
immersive, branching 360° experiences
without coding — hotspots, decision points,
and scored interactions can be layered onto
360° video or photospheres. Publishes to
web, mobile, and VR headset formats.
Integrates with Lectora and reports via xAPI.

CenarioVR is the right tool when:
- The learning context benefits from
  spatial orientation or environmental
  familiarity (safety walkthroughs,
  facility orientation, procedural training
  in complex physical environments)
- 360° video of a real environment is
  available or can be produced
- The organization has VR headsets or
  wants mobile-based immersive delivery
- xAPI reporting on immersive experiences
  is required

CenarioVR is not the right tool when:
- Standard scenario-based or knowledge
  check interactions will serve the
  learning objective equally well
- 360° video production is not feasible
- The learner population has accessibility
  needs that VR/360° formats cannot meet

### What Lectora (Desktop and Online) Is
Lectora is a slide-based e-learning authoring
tool with a long history in the industry —
particularly strong in regulated industries
(healthcare, pharmaceutical, government,
financial services) where Section 508
compliance, SCORM reliability, and
audit trails matter most. It offers
more granular accessibility controls
than either Storyline or Rise,
and has historically been the tool
of choice for organizations with
strict compliance requirements.

### Publishing Formats
**Lectora Desktop and Online:**
- HTML5 (all modern browsers)
- SCORM 1.2
- SCORM 2004
- xAPI (Tin Can)
- AICC
- Section 508-compliant output
- Responsive design (Lectora Online only)
- CD/offline (Lectora Desktop legacy — less common)

**CenarioVR:**
- Web (HTML5, mobile browser)
- xAPI
- VR headset formats (Oculus, HTC Vive)
- Mobile app delivery

### Natively Supported Interaction Types

**Assessment and knowledge check:**
- Multiple choice (single and multi-select)
- True/false
- Fill in the blank
- Matching
- Sequence/ordering
- Hotspot
- Numeric entry
- Short answer
- Essay (text entry)
- Survey questions (Likert, rating)

**Scenario and decision-making:**
- Branching via page actions and 
  conditional logic
- Variable-driven branching 
  (more robust than Storyline natively)
- Decision trees
- Scored branching scenarios

**Navigation and structure:**
- Fully customizable navigation
- Table of contents
- Conditional page display
- Page locking and unlocking
- Chapter/section/page hierarchy

**Media and engagement:**
- Embedded video and audio
- Animated objects
- Screen recording (via Camtasia integration)
- Web objects (embed external content)
- Co-author collaboration 
  (Lectora Online)

### Review and Feedback
Lectora includes **ReviewLink**, 
a built-in stakeholder review tool 
that functions similarly to 
Articulate Review 360.

Key features:
- Shareable review link — 
  no reviewer account required
- Contextual comments on specific pages
- Threaded comment discussion
- Mark comments as resolved
- Version tracking across review cycles

### What Lectora Does Better Than
Storyline or Rise

**Accessibility**
Lectora offers the most granular 
accessibility controls of any major 
authoring tool:
- Full ARIA landmark and role assignment
- Granular tab order control at the 
  object level
- Reading order independent of 
  visual layout
- Robust screen reader support 
  (JAWS, NVDA, VoiceOver)
- Built-in accessibility checker
- Section 508 and WCAG 2.1 AA 
  compliance tools built into the workflow

For organizations in regulated industries 
or those with strict accessibility 
audit requirements, Lectora is often 
the only viable choice.

**Variable and conditional logic**
Lectora's action/condition system is 
more powerful natively than Storyline's 
trigger/variable system — complex 
conditional logic can be built without 
custom JavaScript in scenarios where 
Storyline would require it.

**Collaboration**
Lectora Online supports real-time 
multi-author collaboration — 
a significant advantage over Storyline 
for large team projects.

**SCORM reliability**
Lectora has a long track record of 
rock-solid SCORM communication — 
particularly valued in enterprise LMS 
environments where SCORM compliance 
is audited.

### What Requires Workarounds in Lectora
- **Visual design** — Lectora's interface 
  and default styling are less polished 
  than Storyline or Rise; achieving 
  high-fidelity visual design requires 
  more manual effort
- **Character and asset library** — 
  Lectora's built-in asset library 
  is limited compared to Articulate 360's 
  Content Library
- **Animation** — entrance/exit animations 
  are functional but less fluid than 
  Storyline's

### What Is Not Possible in Lectora Desktop or Online
- **Truly responsive layout** —
  Lectora Online offers responsive design
  but it is not as seamless as Rise
- **Native AI integration** —
  no built-in AI response or
  adaptive engine
- **360° video** — not supported in
  Lectora Desktop or Online; use
  CenarioVR (separate Trivantis product)
  for 360° and VR experiences
- **Built-in branching scenario templates** —
  unlike Rise's scenario block,
  branching must be built manually
  via the action/condition system

### Accessibility in Lectora
Lectora is the industry leader 
for accessibility among authoring tools:
- Full ARIA support
- Granular tab and reading order control
- Built-in accessibility checker 
  with remediation guidance
- Robust screen reader compatibility 
  (JAWS, NVDA, VoiceOver, TalkBack)
- Section 508 compliance output
- WCAG 2.1 AA compliance support

For any project where accessibility 
compliance will be formally audited, 
Lectora is the most defensible choice.

### Lectora's Sweet Spot
Lectora Desktop and Online excel at:
- Regulated industry training
  (healthcare, pharma, government,
  financial services)
- Formally audited Section 508
  or WCAG compliance requirements
- Large team, multi-author projects
  (Lectora Online specifically)
- Enterprise LMS environments requiring
  rock-solid SCORM reliability
- Complex conditional logic without
  custom JavaScript

CenarioVR excels at:
- Safety and procedural training in
  physical environments
- Facility and spatial orientation
- Any context where "being there"
  accelerates learning in ways a
  standard course cannot replicate
- Complex conditional logic without 
  custom code
- Enterprise LMS environments with 
  strict SCORM requirements
- Organizations that need robust 
  audit trail documentation

### Lectora's Limitations to Design Around
- **Visual polish** — achieving 
  Storyline-level visual fidelity 
  requires more design effort
- **Asset library** — plan to source 
  imagery, characters, and icons externally
- **Learning curve** — Lectora's 
  interface is more complex than Rise 
  and arguably steeper than Storyline 
  for new users
- **Community and resources** — 
  Lectora's user community and 
  third-party resource library are 
  smaller than Articulate's

---

## H5P

### The H5P Ecosystem

H5P is an open-source framework for creating interactive HTML5
content. Unlike Storyline, Rise, or Lectora—which are standalone
desktop or cloud applications—H5P is a content type library that
runs inside other platforms. Understanding where H5P lives is
essential before understanding what it does.

**H5P Open Source (free)**
The original, community-maintained version. Runs as a plugin
inside Moodle, WordPress, Canvas, Drupal, and other platforms
that support it. Free to use, but requires a host platform and
some technical comfort to set up. The most common context for
H5P in instructional design is Moodle—H5P is deeply integrated
with Moodle and is a natural choice for organizations already
running Moodle as their LMS.

**H5P.com (freemium)**
A commercial hosted version of H5P that removes the need for
a host platform. Content is created and hosted on H5P.com.
Free tier allows limited content; paid plans unlock more content
types, storage, and reporting. Lower technical barrier than
the open source version but introduces a recurring cost and
platform dependency.

**Which version is relevant:**
For most instructional designers working in organizations that
use Moodle, Canvas, or WordPress — the open source plugin
version is the relevant context. H5P.com is more relevant
for independent designers or small organizations without
an existing LMS. Both produce the same content types;
the difference is in hosting and setup.

Resources:
- h5p.org — open source documentation and content type library
- h5p.com — hosted version
- Moodle H5P integration — docs.moodle.org

### What H5P Is
H5P is not a single tool — it is a library of over 50
distinct interactive content types, each designed for a
specific instructional purpose. This is both its greatest
strength and its steepest learning curve: there is no
single interface to master, because each content type
has its own authoring environment and logic.

H5P is particularly strong in open-source LMS environments
(Moodle, Canvas, WordPress) where budget constraints make
commercial authoring tools impractical. It produces
standards-compliant HTML5 output that is mobile-responsive
by default and reports via xAPI and SCORM 2004 where the
host platform supports it.

The learning curve is real. H5P rewards designers who invest
time learning its content types and configuration options.
Casual or occasional users will find it slower and more
frustrating than commercial tools. It is not the right
choice for designers who need to produce content quickly
without significant upfront investment in learning the platform.

### Key Content Types for Instructional Designers

H5P's 50+ content types range from simple to sophisticated.
The following are the most ID-relevant:

**Branching Scenario**
H5P's most powerful content type for scenario-based learning.
Supports multi-path branching with distinct consequence screens,
embedded media, and scored outcomes. Comparable in concept to
Storyline branching but with a different (and initially less
intuitive) authoring interface. Genuinely capable when mastered.

**Interactive Video**
Overlays questions, hotspots, and navigation points onto
video content. One of H5P's strongest and most distinctive
content types — allows designers to transform existing video
assets into interactive learning experiences. Supports
multiple question types embedded at specific timestamps.

**Course Presentation**
Slide-based content with embedded interactions. Closest
to a traditional e-learning slide deck. Supports a range
of embedded H5P content types within slides. More limited
design control than Storyline but functional for straightforward
content delivery.

**Quiz (Question Set)**
A sequenced set of question types including multiple choice,
true/false, drag and drop, fill in the blank, and mark the words.
Configurable feedback, retry options, and pass/fail thresholds.
Solid for knowledge checks when deep interactivity isn't required.

**Dialog Cards**
Flashcard-style interactions for vocabulary, definitions,
or concept review. Simple to build, effective for spaced
practice content.

**Drag and Drop**
Custom drag-and-drop interactions where designers define
drop zones and draggable elements. Useful for labeling
diagrams, categorization tasks, and matching exercises.
Requires more configuration than it initially appears.

**Image Hotspot**
Clickable hotspots on a static image that reveal information
panels. Useful for equipment identification, spatial
orientation, and visual reference content.

**Accordion**
Expandable content panels. Simple, accessible, useful for
reference material and FAQ-style content where learners
need to explore rather than follow a sequence.

**Timeline**
Chronological content display with media and text. Useful
for historical context, process orientation, and any content
with a temporal dimension.

**Speak the Words / Speak the Words Set**
Speech recognition-based interactions where learners respond
verbally. Uncommon in commercial tools — a genuine differentiator
for language learning or verbal response practice contexts.
Browser support limitations apply.

### Publishing Formats
- HTML5 (all modern browsers, mobile-responsive by default)
- SCORM 2004 (via host platform integration)
- xAPI / Tin Can (where host platform supports it)
- Embedded content (within Moodle, WordPress, Canvas, etc.)
- Standalone embed via H5P.com iframe

Note: H5P does not publish to SCORM 1.2 natively. For
organizations with older LMS infrastructure that requires
SCORM 1.2, this is a significant limitation.

### What H5P Does Well
- **Open source and free:** No licensing cost for the
  core platform — significant advantage in budget-constrained
  environments and nonprofit or educational contexts
- **Moodle integration:** Deep, native integration with
  Moodle — H5P content created inside Moodle grades and
  reports automatically through the Moodle gradebook
- **Mobile-responsive by default:** All H5P content
  renders responsively without additional configuration
- **Interactive video:** One of the best interactive
  video tools available at any price point
- **Branching Scenario depth:** When mastered, H5P
  Branching Scenario produces genuinely sophisticated
  multi-path learning experiences
- **Accessibility:** H5P content types are generally
  well-structured for accessibility, with keyboard
  navigation and screen reader support across most
  content types
- **Community and extensibility:** Active open-source
  community; custom content types can be developed
  for organizations with development resources

### What Is Not Possible in H5P
- **Pixel-perfect visual design:** H5P content types
  have fixed visual templates with limited styling options.
  Designers who need precise control over layout, typography,
  and visual design will find H5P constraining.
- **Custom animations and transitions:** No native support
  for the kind of timeline-based animation available in
  Storyline. Motion is limited to what individual content
  types support.
- **Rapid production:** H5P's learning curve means initial
  production is slower than commercial tools until the
  designer is fluent in the relevant content types.
- **SCORM 1.2:** Not supported natively — a real limitation
  for older LMS environments.
- **Standalone delivery without a host platform:**
  H5P content requires a host (Moodle, WordPress, H5P.com,
  or similar). It cannot be packaged as a self-contained
  deliverable the way a Storyline or Rise export can.
- **Consistent branding across content types:**
  Each content type has its own visual template. Achieving
  a consistent branded look across multiple H5P content
  types in a single course is difficult without custom
  CSS development.

### H5P's Sweet Spot
H5P excels at:
- Moodle-based learning environments where native
  integration and gradebook reporting matter
- Budget-constrained organizations (educational
  institutions, nonprofits, government) where commercial
  licensing is not feasible
- Interactive video — transforming existing video assets
  into interactive learning experiences
- Organizations with developer resources who can extend
  and customize the platform
- Open-source ecosystems where vendor lock-in is a concern
- Designers who are willing to invest time learning the
  platform in exchange for a powerful, free tool

H5P is not the right choice when:
- Rapid production is a priority
- Precise visual design control is required
- The organization uses an LMS that does not support
  H5P integration
- SCORM 1.2 compliance is required
- The designer needs a self-contained, portable output
  file without platform dependencies

### H5P vs. Commercial Tools: The Honest Assessment
H5P is not trying to compete with Storyline or Rise on
production speed or design flexibility. It is a different
tool for a different context. The decision is rarely
"H5P vs. Storyline" — it is usually "H5P because the
budget and platform make commercial tools impractical,
or because Moodle integration is a hard requirement."

For organizations already running Moodle, H5P is often
the obvious first choice for interactive content — not
because it is easier or more flexible than commercial
tools, but because the integration, cost, and open-source
alignment make it the right fit for that environment.


---

## Choosing Among the Tools

| Situation | Recommended Tool |
|---|---|
| Complex branching scenarios | Storyline |
| Mobile-first delivery | Rise |
| Fast development turnaround | Rise |
| Pixel-precise custom design | Storyline |
| Software simulation | Storyline |
| Frequent content updates | Rise |
| High-stakes graded assessment | Storyline |
| Microlearning / reference | Rise |
| Multi-author collaboration | Rise or Lectora |
| Formally audited 508/WCAG compliance | Lectora |
| Regulated industry (healthcare, pharma, gov) | Lectora |
| Complex conditional logic without code | Lectora |
| Enterprise SCORM reliability | Lectora |
| Mixed content + complex interactions | Rise + Storyline blocks |
| Low-bandwidth environments | Storyline (optimized) or Rise (HTML5 local launch) |
| Fast-changing enablement content built outside L&D | Frontline |
| Job aids and quick references from existing docs | Frontline (or Rise) |
| Learner-facing AI help inside a course | Rise (AI Tutor) |
| Avatar-led video or large-scale translation | Articulate 360 AI or Frontline (credit-based) |

---

## A Note on Tool Selection

The best authoring tool is the one 
that fits the project requirements, 
the team's skills, and the organization's 
infrastructure — not the one with the 
most features.

When helping with design decisions, 
Claude will default to the tool 
specified by the designer. If no tool 
is specified and the design involves 
complex branching or interactions, 
Claude will ask which tool is in use 
before making specific recommendations.

---

## Prompting Claude With Tool Context

> *"I'm building a compliance course 
> for a pharmaceutical client in Lectora. 
> They need to pass a formal Section 508 
> audit. What accessibility steps should 
> I build into my development workflow?"*

> *"I need to decide between Storyline 
> and Rise for a new manager onboarding 
> program. Mobile access is important, 
> but so is a branching scenario. 
> What would you recommend?"*

> *"Can I build a three-decision-point 
> branching scenario natively in Rise, 
> or do I need a Storyline block?"*

> *"I'm building in Storyline 360. 
> My client wants 360° video walkthroughs 
> of their facility. Is that feasible?"*

> *"Our sales enablement team just got 
> Frontline. Help me decide which topics 
> they should build themselves and which 
> still need a designed course from L&D, 
> and what review steps we should require."*

> *"Should I turn on AI Tutor for this 
> Rise compliance course? What could go 
> wrong, and how would I test it?"*

---

## References & Further Reading
- Articulate Storyline 360 user guide — 
  articulate.com/support/storyline-360
- Articulate Rise 360 user guide — 
  articulate.com/support/rise-360
- Articulate Review 360 user guide — 
  articulate.com/support/review-360
- Articulate, "Articulate Announces Major 
  Platform Evolution at Articuland 2026" — 
  articulate.com/blog/articulate-announces-major-platform-evolution-at-articuland-2026
- Frontline product page — 
  articulate.com/360/frontline
- Articulate pricing (seats and credits) — 
  articulate.com/pricing
- AI Assistant version history — 
  articulatesupport.com/article/AI-Assistant-Version-History
- Frontline and Nova/credits Q&A threads — 
  community.articulate.com
- Lectora user guide — 
  trivantis.com/lectora/support
- Lectora ReviewLink documentation — 
  trivantis.com/reviewlink
- Articulate community forums — 
  community.articulate.com
- E-Learning Heroes (Articulate community 
  blog and resources) — 
  elearningheroes.com
- Lectora accessibility guide — 
  trivantis.com/accessibility
- WebAIM authoring tool accessibility — 
  webaim.org
- Connie Malamed on authoring tool 
  selection — theelearningcoach.com
