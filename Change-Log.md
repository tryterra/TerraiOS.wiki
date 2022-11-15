# TerraiOS Versions

### 1.2.14
- Fixed a bug where routes data were not gathered correctly sometimes

### 1.2.13
- Allow Freestyle Libre scanning to be more robust (can move away from sensor and put back)

### 1.2.12 
- Fixed a bug where REM/CORE/DEEP sleep samples were not being assigned an InBed sample correctly

### 1.2.11
- Added support to iOS 16 sleep stages

### 1.2.10
- Increased redundancy to Background Delivery to make it trigger a lot more often

### 1.2.9
- Fixed a bug where Asleep Samples from Apple could be outside of in bed times

### 1.2.8
- Added Menstruation data
- Added Glucose samples

### 1.2.7
- Fix BG Delivery Combining Payloads

### 1.2.6
- Add step samples
- Add user entered flag for steps
- Add source gathering

### 1.2.5 
- Fixed multiple inBed samples being ignored

### 1.2.4
- Added extra detections for Body in Background Delivery

### 1.2.3
- Fix on BG Delivery Activity 

### 1.2.2
- Custom NFC reading message

### 1.2.1
- Fix bug where if Freestyle Libre scan causes tag lost error, the app crashes

### 1.2.0 
- Custom Permissions Enum
- New subscriptions data

### 1.1.8
- Permission requesting for speed data fix

### 1.1.7
- Fix bug where getActivity never returned unless mindfulness permission given
- Speed samples for activity added

### 1.1.6
- Device data added for Freestyle Libre scan callback

### 1.1.5
- Background Delivery for every datatype added

### 1.1.4
- Freestyle Libre activation bug fix

### 1.1.3
- Fix bug for background delivery failing on first init

### 1.1.2
- Expose main functions to objC

### 1.1.1
- Bug fix on first initConnection crashing

### 1.1.0 
- Clean up developer experience.
- No longer need to run `initConnection` on every app launch
- Background delivery for Activity/Daily



