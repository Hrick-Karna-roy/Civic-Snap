# CivicSnap — Anti-Fraud Architecture
## Threat Model, Defenses, and Implementation Hints

> **Purpose:** This document codifies every fraud scenario we've identified and the multi-layered defenses against them. Without this layer, the entire platform is meaningless because the data cannot be trusted.
>
> **Audience:** Engineering team, security reviewers, municipal procurement officers.
>
> **Status:** Living document. Update as new attack patterns emerge from pilot operations.
>
> **Version:** 1.0 — May 2026

---

## Table of Contents

1. [The Foundational Principle](#1-the-foundational-principle)
2. [Threat Taxonomy](#2-threat-taxonomy)
3. [The Defense-in-Depth Architecture](#3-the-defense-in-depth-architecture)
4. [Defense Layer Details with Implementation Hints](#4-defense-layer-details-with-implementation-hints)
5. [The Contractor Accountability Problem](#5-the-contractor-accountability-problem)
6. [CCTV / ANPR Integration Strategy](#6-cctv--anpr-integration-strategy)
7. [Karamchari Rights & Ethical Constraints](#7-karamchari-rights--ethical-constraints)
8. [Pattern Analysis & Anomaly Detection](#8-pattern-analysis--anomaly-detection)
9. [Contract Clause Templates](#9-contract-clause-templates)
10. [Phased Rollout Roadmap](#10-phased-rollout-roadmap)
11. [Tracking Implementation Status](#11-tracking-implementation-status)

---

## 1. The Foundational Principle

> **No single actor — citizen, verifier, worker, contractor, supervisor, or admin — can unilaterally determine the truth. Every claim must be triangulated by at least one independent party with no conflict of interest.**

This principle drives every architectural decision in this document. When you're stuck on a design choice, ask: *"Does this give one party the ability to determine truth alone?"* If yes, redesign.

A corollary:

> **The goal is not perfect proof of honest work. The goal is making fraud more expensive than honest work.**

We will never achieve 100% fraud detection. We aim for fraud being so costly to coordinate that rational actors choose honest work instead.

---

## 2. Threat Taxonomy

We have identified the following attack patterns. Each attack must be explicitly defended against in the implementation. New patterns must be added to this taxonomy as discovered.

### 2.1 Fake Reporter Attack
**Description:** Citizen submits a photo of garbage that doesn't exist in real life (AI-generated, photo of another location, old photo).

**Motive:** Earn rewards without civic value; political weaponization (false reports against rivals).

### 2.2 Verifier Collusion Attack
**Description:** Multiple verifiers coordinate to approve fake reports or reject legitimate ones, possibly aligned with political parties.

**Motive:** Earn verifier rewards; political interference; favouring/sabotaging specific reporters.

### 2.3 Reverse Fraud (Worker Cleans, Then Denies)
**Description:** Worker arrives, cleans the area, then takes a photo of the now-clean scene claiming "there was nothing here, we were harassed."

**Motive:** Avoid SLA penalties; punish active reporters; reduce future report volume.

### 2.4 Proxy Worker Attack
**Description:** Worker sends untracked helpers to do the actual cleaning, then arrives at end with phone to claim credit.

**Motive:** Scale fraud — one worker covers many tickets; pocket the labour cost difference.

### 2.5 Contractor-Level Fraud
**Description:** Sanitation contractor uses sub-contractors and unenrolled labour. The enrolled supervisor phones are decoupled from actual workers.

**Motive:** Cost optimization at the expense of accountability; institutional protection of fraudulent crews.

### 2.6 Photo Manipulation Attack
**Description:** Worker or citizen uploads a photo edited, AI-modified, or taken from a different location/time but with spoofed metadata.

**Motive:** Various — fake reports, fake resolutions, false dispute evidence.

### 2.7 Identity Sharing Attack
**Description:** Multiple people share one CivicSnap account to multiply rewards or game verifier assignments.

**Motive:** Multiply earnings; manipulate consensus voting; bypass per-account limits.

### 2.8 Worker Refusal to Acknowledge
**Description:** Worker simply doesn't accept/acknowledge tasks, hoping they expire silently.

**Motive:** Avoid work; force re-assignment to colleagues.

### 2.9 Dispute Weaponization
**Description:** Worker disputes every assignment as "false report" to clog the appeals system and discourage citizen reporting.

**Motive:** Reduce report volume; make platform unusable.

### 2.10 Time-of-Day Gaming
**Description:** Workers concentrate work in low-visibility hours (night) when verifiers/citizens are less likely to cross-check.

**Motive:** Reduce observability; minimize accountability.

### 2.11 Geographic Cluster Gaming
**Description:** A contractor controlling an entire zone manipulates results across all reports in that zone.

**Motive:** Single point of corruption; harder to detect via local sampling.

### 2.12 Reward Laundering
**Description:** Users redeem points/UPI cash through multiple identities to bypass KYC limits.

**Motive:** Bypass anti-money-laundering caps; convert civic rewards into liquid cash.

---

## 3. The Defense-in-Depth Architecture

No single defense stops all attacks. The architecture is a stack of independent signals, each with different attack surfaces. An attacker has to defeat multiple simultaneously to succeed.

```
┌────────────────────────────────────────────────────────────────┐
│  IDENTITY LAYER                                                │
│  ▸ Aadhaar KYC ▸ Phone OTP ▸ Device fingerprinting ▸ 1=1=1     │
└────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────▼──────────────────────────────────┐
│  EVIDENCE LAYER (Hardware & Crypto)                            │
│  ▸ Live camera enforcement ▸ EXIF preservation                 │
│  ▸ Immutable photo storage ▸ Cryptographic hashing             │
│  ▸ Trusted timestamp ▸ GPS accuracy enforcement                │
└─────────────────────────────┬──────────────────────────────────┘
                              │
┌─────────────────────────────▼──────────────────────────────────┐
│  AI VALIDATION LAYER                                           │
│  ▸ AI-gen detection ▸ Scene comparison                         │
│  ▸ Object presence verification ▸ Photo forensics              │
└─────────────────────────────┬──────────────────────────────────┘
                              │
┌─────────────────────────────▼──────────────────────────────────┐
│  BEHAVIORAL LAYER                                              │
│  ▸ Continuous GPS ▸ Movement analysis                          │
│  ▸ Time-on-site ▸ Selfie verification ▸ Live video             │
└─────────────────────────────┬──────────────────────────────────┘
                              │
┌─────────────────────────────▼──────────────────────────────────┐
│  CONSENSUS LAYER                                               │
│  ▸ 5-verifier blind voting ▸ Weighted reputation               │
│  ▸ Random selection ▸ Time-on-screen tracking                  │
└─────────────────────────────┬──────────────────────────────────┘
                              │
┌─────────────────────────────▼──────────────────────────────────┐
│  CROSS-MODAL VERIFICATION LAYER                                │
│  ▸ Citizen counter-verification ▸ Re-verifier dispatch         │
│  ▸ Municipal AVL truck data ▸ ICCC ANPR detection              │
│  ▸ IoT bin sensors ▸ Bystander opportunistic confirmation      │
└─────────────────────────────┬──────────────────────────────────┘
                              │
┌─────────────────────────────▼──────────────────────────────────┐
│  PATTERN DETECTION LAYER                                       │
│  ▸ Anomaly scoring per actor ▸ Cluster analysis                │
│  ▸ Temporal pattern detection ▸ Graph-based collusion ID       │
└─────────────────────────────┬──────────────────────────────────┘
                              │
┌─────────────────────────────▼──────────────────────────────────┐
│  HUMAN OVERSIGHT LAYER                                         │
│  ▸ Random in-person audits ▸ Anonymous tip line                │
│  ▸ Supervisor co-sign on flagged tickets ▸ DPO escalation      │
└────────────────────────────────────────────────────────────────┘
```

---

## 4. Defense Layer Details with Implementation Hints

Each defense is specified with what it does, which attacks it defends against, MVP/pilot/scale categorization, and a code-level hint for Claude Code.

### 4.1 Live Camera Enforcement
- **Defends against:** 2.6 Photo Manipulation, 2.1 Fake Reporter
- **Phase:** MVP
- **Description:** No gallery uploads. All photos must be captured live in-app.
- **Implementation hint:**
  ```typescript
  // React Native (Expo)
  import { CameraView } from 'expo-camera';

  // CRITICAL: Disable photo picker entirely
  // Use Camera component only, never ImagePicker.launchImageLibraryAsync
  // Set allowsEditing={false}, captureMode="manual"
  // Verify image source URI starts with 'file://' from camera, not 'content://'
  ```

### 4.2 EXIF Preservation & Validation
- **Defends against:** 2.6 Photo Manipulation, 2.3 Reverse Fraud
- **Phase:** MVP
- **Description:** Store full EXIF metadata. Validate timestamps, GPS, device, no editing flags.
- **Implementation hint:**
  ```python
  from PIL import Image
  from PIL.ExifTags import TAGS, GPSTAGS

  def validate_exif(image_path):
      img = Image.open(image_path)
      exif = img._getexif() or {}

      checks = {
          'has_gps': 'GPSInfo' in [TAGS.get(k) for k in exif.keys()],
          'has_timestamp': 'DateTimeOriginal' in [TAGS.get(k) for k in exif.keys()],
          'no_software_edit': not any(
              'Photoshop' in str(v) or 'GIMP' in str(v) for v in exif.values()
          ),
          'capture_to_upload_gap_minutes': (
              datetime.now() - exif_datetime
          ).total_seconds() / 60,
      }

      if checks['capture_to_upload_gap_minutes'] > 30:
          return ValidationResult(suspicious=True, reason='stale_photo')
      return ValidationResult(checks)
  ```

### 4.3 Immutable Photo Storage with Cryptographic Hash
- **Defends against:** 2.3 Reverse Fraud, 2.6 Photo Manipulation
- **Phase:** MVP
- **Description:** Photos stored in object storage with object-lock (write-once-read-many). SHA-256 hash recorded at upload, shown to reporter as a receipt.
- **Implementation hint:**
  ```python
  import hashlib
  from google.cloud import storage

  def store_evidence_photo(photo_bytes, report_id):
      photo_hash = hashlib.sha256(photo_bytes).hexdigest()

      client = storage.Client()
      bucket = client.bucket('civicsnap-evidence-mumbai')
      blob = bucket.blob(f'reports/{report_id}/original.jpg')

      # CRITICAL: bucket must have retention_policy.is_locked = True
      # so even platform admins cannot delete
      blob.upload_from_string(photo_bytes, content_type='image/jpeg')
      blob.metadata = {'sha256': photo_hash, 'uploaded_at': now_iso()}
      blob.patch()

      # Store hash on append-only audit log
      audit_log.append({
          'event': 'evidence_photo_stored',
          'report_id': report_id,
          'sha256': photo_hash,
          'timestamp': now_iso()
      })
      return photo_hash
  ```

### 4.4 AI-Generated Image Detection
- **Defends against:** 2.1 Fake Reporter, 2.6 Photo Manipulation
- **Phase:** MVP
- **Description:** Use Gemini Vision multimodal model or specialized classifier to detect AI-generated content.
- **Implementation hint:**
  ```python
  from google import genai

  async def detect_ai_generated(image_bytes):
      client = genai.Client()
      response = await client.aio.models.generate_content(
          model='gemini-2.5-flash',
          contents=[
              {'inline_data': {
                  'mime_type': 'image/jpeg',
                  'data': base64.b64encode(image_bytes).decode()
              }},
              "Analyze this photo. Is it AI-generated, deepfake, or edited? "
              "Return JSON: {ai_generated: bool, confidence: 0-1, reason: str}"
          ]
      )
      return parse_json(response.text)
  ```

### 4.5 AI Scene Comparison
- **Defends against:** 2.3 Reverse Fraud, 2.4 Proxy Worker
- **Phase:** Pilot
- **Description:** Compare citizen's original photo with worker's before-photo. They must show the same scene.
- **Implementation hint:**
  ```python
  async def compare_scenes(original_photo, worker_before_photo):
      client = genai.Client()
      response = await client.aio.models.generate_content(
          model='gemini-2.5-flash',
          contents=[
              {'inline_data': {'mime_type': 'image/jpeg', 'data': original_b64}},
              {'inline_data': {'mime_type': 'image/jpeg', 'data': worker_b64}},
              """Compare these two photos. Photo A is a citizen's report of a
              civic issue. Photo B is a worker's before-cleaning photo.
              Should show the same scene with same issue visible.

              Return JSON: {
                same_location: bool,
                same_issue_visible: bool,
                similarity_score: 0-1,
                discrepancy_reason: str or null
              }"""
          ]
      )
      result = parse_json(response.text)
      if not result['same_issue_visible']:
          flag_for_review('worker_before_photo_shows_no_issue')
      return result
  ```

### 4.6 Mandatory Worker Workflow Enforcement
- **Defends against:** 2.3 Reverse Fraud, 2.4 Proxy Worker
- **Phase:** MVP
- **Description:** Worker app enforces strict sequence: Acknowledge → Arrive → Before-photo → Selfie → Clean → After-photo. Each step gates the next.
- **Implementation hint:**
  ```python
  class WorkerTaskState(Enum):
      ASSIGNED = 'assigned'
      ACKNOWLEDGED = 'acknowledged'
      EN_ROUTE = 'en_route'
      ARRIVED = 'arrived'           # GPS verified within 50m
      BEFORE_PHOTO_TAKEN = 'before_photo_taken'
      ARRIVAL_SELFIE_TAKEN = 'arrival_selfie_taken'
      WORKING = 'working'
      AFTER_PHOTO_TAKEN = 'after_photo_taken'
      SUBMITTED = 'submitted'

  # Cannot skip states. Cannot go backwards.
  # Each transition logged to audit_log.
  # If worker tries to submit without before-photo:
  #   raise WorkflowError("Cannot submit without before-photo")
  ```

### 4.7 Continuous GPS Tracking from Task Acceptance
- **Defends against:** 2.4 Proxy Worker, 2.8 Worker Refusal
- **Phase:** MVP
- **Description:** Worker phone reports GPS every 30 seconds during active task, from acceptance to submission.
- **Implementation hint:**
  ```typescript
  // React Native worker app
  import * as Location from 'expo-location';
  import * as TaskManager from 'expo-task-manager';

  TaskManager.defineTask('WORKER_GPS_TRACK', async ({ data, error }) => {
      const { locations } = data;
      await api.post('/worker/gps-ping', {
          locations: locations.map(l => ({
              lat: l.coords.latitude,
              lng: l.coords.longitude,
              accuracy: l.coords.accuracy,
              speed: l.coords.speed,
              timestamp: l.timestamp,
              activity_recognized: l.activity  // walking/driving/stationary
          }))
      });
  });

  // On task accept:
  await Location.startLocationUpdatesAsync('WORKER_GPS_TRACK', {
      accuracy: Location.Accuracy.High,
      timeInterval: 30000,        // 30s
      distanceInterval: 10,        // or 10m, whichever first
      showsBackgroundLocationIndicator: true,
      foregroundService: {
          notificationTitle: 'CivicSnap — task in progress',
          notificationBody: 'GPS tracking active during your work'
      }
  });
  ```

### 4.8 Movement Pattern Analysis
- **Defends against:** 2.3 Reverse Fraud, 2.4 Proxy Worker
- **Phase:** MVP
- **Description:** Analyze GPS trail for plausible cleaning activity — walking, stationary periods, total time on site.
- **Implementation hint:**
  ```python
  def analyze_worker_movement(worker_id, report_id):
      pings = db.query(WorkerGPSPing).filter(
          WorkerGPSPing.worker_id == worker_id,
          WorkerGPSPing.report_id == report_id
      ).order_by(WorkerGPSPing.timestamp).all()

      report = db.query(Report).get(report_id)

      on_site = [p for p in pings if haversine(p.location, report.location) < 100]
      if not on_site:
          return FraudFlag('WORKER_NEVER_ARRIVED')

      on_site_duration_sec = (on_site[-1].timestamp - on_site[0].timestamp).total_seconds()
      if on_site_duration_sec < 180:
          return FraudFlag('INSUFFICIENT_TIME_ON_SITE')

      movement_meters = sum(
          haversine(on_site[i].location, on_site[i+1].location)
          for i in range(len(on_site) - 1)
      )
      if movement_meters < 20:
          return FraudFlag('NO_PHYSICAL_ACTIVITY')

      # Pre-acceptance delay check (proxy worker indicator)
      acceptance = db.query(TaskAcceptance).filter_by(report_id=report_id).first()
      first_movement = next((p for p in pings if p.speed > 0.5), None)
      if first_movement and (first_movement.timestamp - acceptance.timestamp).total_seconds() > 600:
          return FraudFlag('PRE_TRAVEL_DELAY_SUSPICIOUS')

      return FraudFlag.NONE
  ```

### 4.9 Selfie Verification at Arrival
- **Defends against:** 2.4 Proxy Worker, 2.7 Identity Sharing
- **Phase:** MVP
- **Description:** Front-camera selfie at arrival, matched against enrolled worker photo via face recognition API.
- **Implementation hint:**
  ```python
  # Use AWS Rekognition or Google Cloud Vision face match
  # Or AzureFace API
  async def verify_worker_identity(worker_id, arrival_selfie_bytes):
      enrolled_photo = await get_enrolled_face(worker_id)
      similarity = await face_match_api(enrolled_photo, arrival_selfie_bytes)
      if similarity < 0.85:
          flag_for_review('possible_identity_substitution')
          return False
      return True
  ```

### 4.10 Random Selfie Pings During Work
- **Defends against:** 2.4 Proxy Worker
- **Phase:** Pilot
- **Description:** Random 1-2 selfie prompts during active task. Must respond within 60 seconds.
- **Implementation hint:**
  ```python
  # Server-side scheduler
  async def schedule_random_selfie_check(task_id, estimated_duration_min):
      check_times = sorted([
          random.randint(60, estimated_duration_min * 60 - 60)
          for _ in range(random.randint(1, 2))
      ])
      for t in check_times:
          celery.apply_async(
              send_selfie_prompt,
              args=[task_id],
              countdown=t
          )
  ```

### 4.11 Mandatory "Worker with Issue" Before-Photo
- **Defends against:** 2.4 Proxy Worker
- **Phase:** MVP
- **Description:** Before-photo must include the worker's face/ID-badge with the issue visible in the same frame.
- **Implementation hint:**
  ```python
  async def validate_worker_with_issue_photo(photo_bytes, worker_id):
      # Detect both: a face + the issue category objects
      detections = await vision_api.detect_objects(photo_bytes)

      has_person = any(d.label == 'person' for d in detections)
      has_issue_object = any(
          d.label in ISSUE_CATEGORY_OBJECTS[report.category]
          for d in detections
      )

      if not has_person:
          return ValidationError('worker_face_not_visible')
      if not has_issue_object:
          return ValidationError('reported_issue_not_visible_in_photo')

      # Face match against enrolled worker
      face_match = await verify_worker_identity(worker_id, photo_bytes)
      if not face_match:
          return ValidationError('face_does_not_match_assigned_worker')

      return ValidationSuccess()
  ```

### 4.12 Time-Lapse Analysis on Before/After Photos
- **Defends against:** 2.3 Reverse Fraud
- **Phase:** MVP
- **Description:** Time gap between before and after photo must be plausible for the work performed.
- **Implementation hint:**
  ```python
  MIN_WORK_DURATION_SECONDS = {
      'garbage_small': 120,        # 2 min
      'garbage_large': 600,        # 10 min
      'drain_blocked': 1200,       # 20 min
      'pothole': 1800,             # 30 min
      'streetlight': 600
  }

  def validate_work_duration(report):
      gap = (report.after_photo_time - report.before_photo_time).total_seconds()
      min_required = MIN_WORK_DURATION_SECONDS.get(report.category, 300)
      if gap < min_required:
          return FraudFlag(f'work_too_fast_for_{report.category}')
      return None
  ```

### 4.13 10-Second Video for High-Risk Tasks
- **Defends against:** 2.3 Reverse Fraud, 2.4 Proxy Worker, 2.6 Photo Manipulation
- **Phase:** Pilot (selective)
- **Description:** For workers with low trust score or flagged tasks, require a 10-second panning video before cleaning.
- **Implementation hint:** Use expo-camera videoMode. Store as MP4 in evidence bucket. Run Gemini Vision analysis on first/middle/last frames.

### 4.14 Blind Voting in Consensus
- **Defends against:** 2.2 Verifier Collusion
- **Phase:** MVP
- **Description:** Verifiers cannot see other verifiers' votes until quorum is reached.
- **Implementation hint:**
  ```python
  # Vote API returns vote count but not breakdown until quorum
  @router.get('/verifier/vote-status/{report_id}')
  async def vote_status(report_id, current_user):
      votes = db.query(Vote).filter_by(report_id=report_id).all()
      quorum_reached = len(votes) >= 5

      if not quorum_reached and current_user.role == 'verifier':
          return {'count': len(votes), 'my_vote': get_my_vote(votes, current_user)}
      return {'count': len(votes), 'breakdown': full_tally(votes)}
  ```

### 4.15 Random Verifier Selection
- **Defends against:** 2.2 Verifier Collusion, 2.11 Geographic Cluster Gaming
- **Phase:** MVP
- **Description:** Verifiers selected randomly within geo-radius, no consecutive assignments to same zone.
- **Implementation hint:** Already in development.md section 3.3. Reinforce: `ORDER BY RANDOM()` is critical; do NOT order by reputation.

### 4.16 Time-on-Screen Tracking for Verifiers
- **Defends against:** 2.2 Verifier Collusion (rubber-stamp voting)
- **Phase:** MVP
- **Description:** Verifiers must spend minimum 15 seconds viewing the photo before vote button enables.
- **Implementation hint:**
  ```typescript
  // WhatsApp interactive button or mini-app
  // Track time photo is on screen via WebView event or app instrumentation
  // Reject votes where time_on_screen_seconds < 15
  ```

### 4.17 Citizen Counter-Verification (24-Hour Window)
- **Defends against:** 2.3 Reverse Fraud, 2.4 Proxy Worker
- **Phase:** MVP
- **Description:** After worker resolves, original reporter has 24 hours to confirm/dispute resolution.
- **Implementation hint:** WhatsApp interactive message with 3 buttons: ✅ Confirmed clean | ❌ Issue still there | 🚨 Worker is lying. Fraud claim triggers section 4.18.

### 4.18 Dispute-Triggered Re-Verifier Dispatch
- **Defends against:** 2.3 Reverse Fraud, 2.9 Dispute Weaponization
- **Phase:** Pilot
- **Description:** If citizen disputes resolution OR worker disputes report, 3 fresh verifiers dispatched to physically check.
- **Implementation hint:** New voting round with stricter rules: physical visit required, GPS check-in to ±20m, higher reputation weight (1.5x).

### 4.19 Municipal AVL Truck GPS Cross-Check
- **Defends against:** 2.4 Proxy Worker, 2.5 Contractor-Level Fraud
- **Phase:** Pilot (where available)
- **Description:** Query municipal AVL API to confirm sanitation truck was at reported location during work window.
- **Implementation hint:**
  ```python
  # Per-city configuration
  CITY_AVL_PROVIDERS = {
      'indore': IndoreAVLClient(api_url=..., api_key=...),
      'surat': SuratAVLClient(...),
  }

  async def cross_check_truck_presence(report):
      avl = CITY_AVL_PROVIDERS.get(report.zone.city_id)
      if not avl:
          return None  # No AVL data available

      trucks_at_location = await avl.query(
          lat=report.location.lat,
          lng=report.location.lng,
          radius_m=100,
          start=report.dispatched_at,
          end=report.resolved_at
      )
      return {'cross_checked': True, 'trucks_present': trucks_at_location}
  ```

### 4.20 ICCC ANPR Number Plate Detection
- **Defends against:** 2.4 Proxy Worker, 2.5 Contractor-Level Fraud
- **Phase:** Scale (per-city integration)
- **Description:** Query Smart City ICCC ANPR API to confirm sanitation vehicle number plate was detected near location.
- **Implementation hint:** See Section 6 below for full integration plan. API contract should be: `GET /anpr/vehicle-detections?plate=X&lat=Y&lng=Z&radius_m=R&start=T1&end=T2` returning binary detected/not + camera_id + timestamps.

### 4.21 IoT Bin Sensor Cross-Check
- **Defends against:** 2.3 Reverse Fraud, 2.4 Proxy Worker
- **Phase:** Scale (Indore/Surat-like cities)
- **Description:** Where smart bins exist, check fill-level drop during work window.
- **Implementation hint:** Most smart bins use SigFox/LoRa networks with public APIs from the city Smart City SPV. Standard MQTT or HTTP polling.

### 4.22 Behavioral Anomaly Detection per Actor
- **Defends against:** All attack patterns (long-term)
- **Phase:** Pilot+
- **Description:** ML model trained on resolved tickets identifies workers, contractors, or verifiers with statistical outlier behavior.
- **Implementation hint:**
  ```python
  # Feature engineering for anomaly detection
  features_per_worker_per_month = {
      'avg_on_site_minutes': float,
      'percent_tasks_disputed': float,
      'percent_tasks_false_report_claim': float,
      'avg_movement_meters_on_site': float,
      'photo_quality_avg_score': float,
      'citizen_confirmation_rate': float,
      'pre_travel_delay_avg_sec': float,
      'work_hour_distribution': dict,  # which hours of day
      'zone_diversity_index': float,
      'team_size_inferred': int  # via GPS density nearby
  }
  # Use IsolationForest or LOF (Local Outlier Factor)
  # Flag workers > 2 standard deviations from peer mean for review
  ```

### 4.23 Graph-Based Collusion Detection
- **Defends against:** 2.2 Verifier Collusion, 2.5 Contractor-Level Fraud
- **Phase:** Scale
- **Description:** Network analysis to detect verifier groups that always vote together, or workers who always operate in same untracked clusters.
- **Implementation hint:** Use NetworkX. Construct verifier co-voting graph (edge = both voted same on same report). Communities detected via Louvain method. Suspicious if community votes >90% same direction with high statistical significance.

### 4.24 Random In-Person Audits
- **Defends against:** All attack patterns
- **Phase:** Pilot
- **Description:** 1 in 50 closed tickets gets physical re-inspection by neutral municipal officer.
- **Implementation hint:** Random selection weighted by worker trust score (lower score = higher audit probability). Audit officer has separate app role with restricted permissions.

### 4.25 Anonymous Helper Tip Line
- **Defends against:** 2.4 Proxy Worker, 2.5 Contractor-Level Fraud
- **Phase:** Pilot
- **Description:** WhatsApp number where untracked helpers can report being asked to do work that another person claims credit for.
- **Implementation hint:** Separate Meta WhatsApp number. End-to-end encrypted tip ingestion. Tipster identity stored in separate encrypted database with two-person-rule access. Reward via UPI to anonymous wallet ID.

### 4.26 Legitimate Team Mode
- **Defends against:** 2.4 Proxy Worker
- **Phase:** Pilot
- **Description:** Allow workers to formally add helpers to a task. Multiple GPS signatures = proof, not suspicion.
- **Implementation hint:**
  ```python
  class TaskTeam(Base):
      task_id = Column(UUID, ForeignKey('reports.id'))
      lead_worker_id = Column(UUID, ForeignKey('users.id'))
      helper_user_ids = Column(ARRAY(UUID))  # all helpers
      reward_split = Column(JSON)  # how points split among team
  ```
  Each helper gets a lightweight account, GPS tracked, separate selfie required at arrival.

---

## 5. The Contractor Accountability Problem

This is the **structural problem** that any technical defense alone cannot solve. Indian municipal sanitation is delivered via:

```
Municipality → Contractor → Sub-contractor → Supervisor → Karamchari
```

The person holding the CivicSnap-enabled phone is several layers removed from the person doing the cleaning. Technology must work WITH contract terms, not against them.

### 5.1 Three Strategic Approaches

| Approach | Description | Pros | Cons |
|---|---|---|---|
| **A. Track contractor only** | Only supervisor phones. Contract-level SLA. | Aligns with procurement | Field-level fraud hidden |
| **B. Track every karamchari** | Provide phones to all workers | Granular accountability | Massive cost, union resistance |
| **C. Hybrid: contractor + independent verification** | Supervisor tracked + AVL/ANPR/citizen verification | Pragmatic, scalable | Requires external infrastructure |

**Recommended: Approach C.** Layer technology with contract terms.

### 5.2 What Has to Be in the Contract

When the municipality awards a sanitation contract that integrates with CivicSnap, the contract must require:

1. All sanitation vehicles registered with the platform (number plate, ownership, driver)
2. Each crew has at least one CivicSnap-enrolled supervisor with active phone during shift
3. Vehicle GPS hardware required (₹2,000-3,000 per vehicle, recoverable through contract)
4. Vehicle number plate detection via ICCC ANPR (where city has it)
5. SLA breach penalty schedule (5%/10%/15% breach → escalating financial penalties)
6. Surprise audit consent: 1% random in-person verification by municipal officer
7. Karamchari rights clause: workers protected from retaliation for tips/whistleblowing
8. Termination clauses for systemic fraud (3 confirmed incidents in 6 months)

### 5.3 What the Platform Tracks at Each Level

```
Municipality:    Ward-level Green Score, contract compliance %, total spend efficiency
Contractor:      SLA compliance %, fraud incident count, citizen satisfaction
Sub-contractor:  Resolution time per zone, worker performance distribution
Supervisor:      Phone GPS, photo evidence, selfie verifications
Karamchari:      Optional via team-mode (consensual, with privacy protection)
Vehicle:         GPS/AVL data, ANPR detections
```

The system is **most strict at the supervisor level** (they have the phone and the institutional accountability) and **least invasive at the karamchari level** (to protect vulnerable workers).

---

## 6. CCTV / ANPR Integration Strategy

CCTV access in Indian cities is realistic but slow. Here is the honest roadmap.

### 6.1 Reality of CCTV Infrastructure

Most Indian Tier-1 and Smart Cities have **Integrated Command & Control Centres (ICCC)** built under the Smart Cities Mission. These already run ANPR (Automatic Number Plate Recognition) for traffic. We're not asking for new capability — we're asking for output of existing capability.

### 6.2 What to Ask For

Do NOT ask for raw CCTV footage. Ask for a single binary API:

```
GET /api/anpr/vehicle-detection
Query params:
  vehicle_number: "MH-12-AB-1234"
  lat: 18.5204
  lng: 73.8567
  radius_m: 500
  start_time: ISO8601
  end_time: ISO8601

Response:
{
  "detected": true,
  "detections": [
    {
      "camera_id": "cam_pune_kothrud_42",
      "timestamp": "2026-05-19T10:23:15Z",
      "confidence": 0.94
    }
  ]
}
```

This avoids privacy issues entirely — no faces, no plates of other vehicles, no raw video.

### 6.3 Whom to Approach

| Authority | Approach |
|---|---|
| Smart City SPV CEO | ✅ Primary contact — they own ICCC |
| Municipal Commissioner | Co-sponsor of integration |
| State Smart City Mission HQ | For multi-city scale |
| Police Commissioner | Avoid for sanitation use case |
| ICCC vendor (Honeywell/NEC/TechM) | Technical implementation |

### 6.4 Realistic Cost & Timeline

| Item | Cost | Timeline |
|---|---|---|
| MoU drafting + legal | ₹2-5 lakh | 30-60 days |
| ICCC vendor API build | ₹5-15 lakh | 60-120 days |
| Integration on our side | Engineering only | 30-45 days |
| Per-city total | ₹10-25 lakh | 6-12 months |

### 6.5 MVP Cannot Depend on This

Build the system so CCTV/ANPR is an enhancement. Day 1 works without it. Day 365 has it in 2-3 cities. Day 1000 has it across Smart Cities Mission catchment.

---

## 7. Karamchari Rights & Ethical Constraints

This section is non-negotiable. A platform that increases the exploitation of safai karamcharis cannot be deployed in India for both ethical and political reasons.

### 7.1 The Reality

Most sanitation workers in India are:
- From Dalit / Scheduled Caste communities
- On daily-wage or contract terms with no protections
- Migrant labour in many metros
- Historically subject to caste-based discrimination

### 7.2 Non-Negotiable Privacy & Rights Protections

1. **Karamchari identity hidden** from public dashboards and citizens
2. **Tracking only during shift hours** — no off-hours surveillance
3. **Personal location data NOT shared with contractor leadership** beyond aggregate compliance metrics
4. **Workers get a copy of their own data** on request
5. **Cannot be fired solely on platform data** without due process review
6. **Right to dispute** any flag or anomaly score
7. **Right to opt out** of voluntary team-mode (mandatory tracking only at supervisor level)
8. **Karamchari unions get oversight role** — they review platform policies that affect workers
9. **Anonymous tip line for retaliation** complaints
10. **Annual transparency report** on platform-driven actions against workers

### 7.3 Union Engagement

Safai karamchari unions are politically powerful, especially in:
- BMC Mumbai (Municipal Mazdoor Union)
- MCD Delhi (multiple unions)
- BBMP Bangalore (Pourakarmika unions)
- Kolkata Municipal Corporation

**Engagement protocol before any deployment:**

1. Meet union leadership before approaching municipality
2. Co-design tracking policies that respect worker dignity
3. Get written endorsement (helps with municipal sales)
4. Establish standing grievance committee with union seats
5. Annual policy review with union input

**If unions oppose: do not deploy.** Worse than no deployment is a deployment that gets pulled after backlash.

---

## 8. Pattern Analysis & Anomaly Detection

Individual incidents are ambiguous. Patterns are damning. The platform must continuously analyze behavior to catch fraud invisible at the single-transaction level.

### 8.1 Per-Actor Anomaly Scoring

Build a daily batch job that computes anomaly scores for every active actor:

```python
# Pseudocode
def compute_worker_anomaly_score(worker_id, lookback_days=30):
    peer_baseline = get_peer_baseline(worker_id)  # same zone, same role
    my_stats = get_worker_stats(worker_id, lookback_days)

    z_scores = {
        'avg_on_site_minutes': z_score(my_stats.avg_on_site_minutes, peer_baseline),
        'false_report_claim_rate': z_score(my_stats.false_rate, peer_baseline),
        'citizen_dispute_rate': z_score(my_stats.dispute_rate, peer_baseline),
        'photo_validation_fail_rate': z_score(my_stats.photo_fails, peer_baseline),
    }

    anomaly_score = max(abs(z) for z in z_scores.values())

    if anomaly_score > 2.5:
        flag_for_audit(worker_id, z_scores)
    if anomaly_score > 4:
        suspend_pending_review(worker_id)
```

### 8.2 Cluster Analysis

```python
# Verifier collusion detection
def detect_verifier_clusters(timeframe_days=30):
    co_voting_graph = build_graph(
        nodes=active_verifiers,
        edges=co_voted_same_on_report
    )
    communities = louvain_method(co_voting_graph)
    for community in communities:
        if len(community) > 3:
            agreement_rate = compute_agreement(community)
            if agreement_rate > 0.92:  # statistically suspicious
                flag_cluster_for_review(community)
```

### 8.3 Temporal Pattern Detection

Workers who concentrate work during low-observability hours (2-5 AM), workers who cluster all "false report" claims on Sundays, contractors whose breach rate spikes only during festival months — all detectable through time-series analysis.

---

## 9. Contract Clause Templates

These are template clauses for municipalities to include in sanitation contracts that adopt CivicSnap. Provide these to your municipal sales contacts.

### 9.1 Platform Integration Clause

> *"The Contractor shall integrate operations with the CivicSnap municipal accountability platform. All vehicles deployed under this contract shall be registered with the platform including number plate, ownership, and current driver. Each operational crew shall designate at least one Supervisor with an active CivicSnap-enrolled smartphone for the duration of every shift."*

### 9.2 Evidence Compliance Clause

> *"Every resolution of a citizen-reported issue under this contract shall be supported by: (a) Supervisor GPS check-in within 50 meters of reported location, (b) Supervisor selfie matching enrolled biometric, (c) Photographic evidence of issue state before and after work, (d) Time-stamped resolution within Service Level Agreement targets."*

### 9.3 SLA & Penalty Schedule

> *"The Contractor's monthly SLA breach rate shall trigger the following penalties:*
> - *Breach rate 0-5%: No action*
> - *Breach rate 5-10%: Written warning*
> - *Breach rate 10-15%: 2% of monthly invoice withheld*
> - *Breach rate 15-25%: 5% withheld + mandatory remediation plan*
> - *Breach rate >25%: 10% withheld + contract review initiated"*

### 9.4 Audit Consent Clause

> *"The Contractor consents to random in-person verification audits by Municipal staff on 1% of resolved tickets without prior notice. Failure rate exceeding 5% in any rolling 90-day period shall constitute material breach of contract."*

### 9.5 Fraud Termination Clause

> *"Three (3) or more confirmed incidents of systemic fraud, including but not limited to falsifying evidence, proxy worker assignment, or coordinated dispute weaponization, within any 6-month period shall constitute grounds for immediate contract termination and disqualification from future Municipal contracts for 5 years."*

### 9.6 Karamchari Rights Clause

> *"The Contractor shall not retaliate against any worker who utilizes the CivicSnap anonymous tip line. Platform data shall not be the sole basis for any disciplinary action against a worker without independent verification. Workers shall have the right to access their own data and dispute any flag. The Contractor shall provide annual transparency report on all platform-driven actions affecting workers."*

---

## 10. Phased Rollout Roadmap

### Phase 1 — MVP (Weeks 1-2)
Implement minimum viable anti-fraud:
- 4.1 Live camera enforcement
- 4.2 EXIF validation
- 4.3 Immutable photo storage + hash
- 4.4 AI-gen detection (basic)
- 4.6 Worker workflow enforcement
- 4.7 Continuous GPS tracking
- 4.8 Movement analysis (basic rules, no ML)
- 4.9 Arrival selfie verification
- 4.11 Worker-with-issue photo requirement
- 4.12 Time-lapse work duration check
- 4.14 Blind voting
- 4.15 Random verifier selection
- 4.16 Verifier time-on-screen
- 4.17 Citizen counter-verification

### Phase 2 — Pilot (Months 1-3)
Add operational defenses:
- 4.5 AI scene comparison (Gemini Vision)
- 4.10 Random selfie pings
- 4.13 10-sec video for flagged workers
- 4.18 Dispute-triggered re-verification
- 4.22 Anomaly detection (rules-based first, then ML)
- 4.24 Random in-person audits
- 4.25 Anonymous tip line
- 4.26 Legitimate team mode
- AVL integration (4.19) where city has it

### Phase 3 — Scale (Months 4-12)
- 4.20 ICCC ANPR integration (per city)
- 4.21 IoT bin sensor integration (where exists)
- 4.23 Graph-based collusion detection
- Full ML anomaly model with retraining
- Cross-city pattern detection
- Public audit trail (blockchain optional)

---

## 11. Tracking Implementation Status

Use this checklist during build. Update status as features ship. Share with Claude Code at each session start.

```
LEGEND: [ ] not started | [~] in progress | [x] complete | [!] needs review

PHASE 1 — MVP (Weeks 1-2)
[ ] 4.1  Live camera enforcement (React Native)
[ ] 4.2  EXIF preservation & validation (backend)
[ ] 4.3  Immutable photo storage with SHA-256 hash
[ ] 4.4  AI-gen detection via Gemini Vision
[ ] 4.6  Worker workflow state machine
[ ] 4.7  Continuous GPS tracking task
[ ] 4.8  Movement analysis (basic rules)
[ ] 4.9  Arrival selfie + face match
[ ] 4.11 Worker-with-issue photo validation
[ ] 4.12 Time-lapse duration check
[ ] 4.14 Blind voting (vote API)
[ ] 4.15 Random verifier selection
[ ] 4.16 Verifier time-on-screen tracking
[ ] 4.17 Citizen counter-verification WhatsApp flow

PHASE 2 — PILOT (Months 1-3)
[ ] 4.5  AI scene comparison
[ ] 4.10 Random selfie pings during work
[ ] 4.13 Video evidence for flagged workers
[ ] 4.18 Dispute-triggered re-verification
[ ] 4.19 Municipal AVL integration (per city)
[ ] 4.22 Anomaly detection (rule-based)
[ ] 4.24 Random audit dispatch system
[ ] 4.25 Anonymous tip line setup
[ ] 4.26 Legitimate team mode

PHASE 3 — SCALE (Months 4-12)
[ ] 4.20 ICCC ANPR integration (per city)
[ ] 4.21 IoT bin sensor integration
[ ] 4.23 Graph-based collusion detection
[ ] 4.22 ML anomaly model (training + retraining pipeline)
[ ] 8.x   Cross-city pattern aggregation
[ ] 9.x   Contract clause template library
[ ] 10.x  Union engagement playbook deployed
```

---

## Final Note for Engineers

This document is the **product**. CivicSnap without anti-fraud architecture is just another complaint portal. Anti-fraud is what makes the data trustworthy, the rewards defensible, and the municipality willing to write contracts that depend on platform output.

Treat this document as the highest-priority technical specification. Every other feature can be cut for MVP — but you cannot ship without Phase 1 of this list. A platform that gets gamed in week 1 of pilot is a platform that never reaches week 4.

When in doubt, refer back to the foundational principle:

> *"No single actor can determine truth alone."*

If your current code lets one party do that, you have a fraud vulnerability. Find the second independent signal that must corroborate.

---

*See also: `idea.md` (business case), `development.md` (full technical spec), `stakeholder_playbook.md` (how to engage each party), `pitch_deck.md` (demo structure).*
