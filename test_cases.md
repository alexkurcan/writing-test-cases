# TikTok Video Upload Test Cases

## Test Case 1

**ID:** TC_UPLOAD_001  
**Title:** Upload a portrait MP4 recorded using the in-app camera  
**Requirement:** Supported formats, orientation handling  
**Test Type:** Positive/Black Box  

**Preconditions:**
- User is logged in
- Camera permission is granted

**Steps:**
1. Tap “+” and select “Camera”
2. Record a 25 sec video in portrait mode
3. Review the recording
4. Tap “Post”

**Test Data:**
- Format: MP4  
- Size: 42MB  
- Length: 25 secs  
- Orientation: Portrait (9:16 aspect ratio)

**Expected Result:**
- Video uploads successfully
- Video displays with correct orientation on profile

**Priority:** High

---

## Test Case 2

**ID:** TC_UPLOAD_002  
**Title:** Upload a video near the limit of a MOV video over a stable Wi-Fi connection
**Requirement:** File size limit handling  
**Test Type:** Positive/Boundary Cases

**Preconditions:**
- User is logged in
- Device is connected to Wi-Fi

**Steps:**
1. Select `close_to_max.mov` from gallery
2. Tap “Post”

**Test Data:**
- Format: MOV  
- Size: 287MB  
- Length: 9 mins 45 secs

**Expected Result:**
- Upload completes successfully without errors

**Priority:** High

---

## Test Case 3

**ID:** TC_UPLOAD_003  
**Title:** Reject a renamed non-video file that has been disguised as a MP4  
**Requirement:** File type validation  
**Test Type:** Negative/Security Cases

**Steps:**
1. Select `not_a_video.mp4` (renamed image file)
2. Attempt to upload

**Test Data:**
- Extension: .mp4  
- Actual file type: JPG

**Expected Result:**
- Error message indicating invalid media type
- Upload is blocked

**Priority:** High

---

## Test Case 4

**ID:** TC_UPLOAD_004  
**Title:** Reject a video that exceeds the size limit by 1MB  
**Requirement:** Maximum file size (287MB)  
**Test Type:** Negative/Boundary Cases

**Steps:**
1. Select `over_the_max.mp4`
2. Tap “Post”

**Test Data:**
- Format: MP4  
- Size: 288MB

**Expected Result:**
- Upload fails with file size limit error message

**Priority:** High

---

## Test Case 5

**ID:** TC_UPLOAD_005  
**Title:** Upload a video that is exactly at the minimum duration of a video file 
**Requirement:** Minimum video length
**Test Type:** Boundary/Positive Cases

**Steps:**
1. Select `exact_at_min.mp4`
2. Tap “Post”

**Test Data:**
- Length: Exactly 3 secs

**Expected Result:**
- Video uploads successfully

**Priority:** High

---

## Test Case 6

**ID:** TC_UPLOAD_006  
**Title:** Reject video that exceeds duration limit by 1 second  
**Requirement:** Maximum video length  
**Test Type:** Negative/Boundary Cases

**Steps:**
1. Select `barely_over_max.mp4`
2. Tap “Post”

**Test Data:**
- Length: 10 mins 1 second

**Expected Result:**
- Error message displayed
- Upload fails

**Priority:** High

---

## Test Case 7

**ID:** TC_UPLOAD_007  
**Title:** Upload a video with a caption containing only whitespace  
**Requirement:** Caption validation  
**Test Type:** Edge Case/Positive Cases

**Steps:**
1. Upload a valid video
2. Enter only spaces in caption field
3. Tap “Post”

**Test Data:**
- Caption: `"    "` (whitespace or only spaces)

**Expected Result:**
- Video uploads successfully
- Caption is treated as empty

**Priority:** Medium

---

## Test Case 8

**ID:** TC_UPLOAD_008  
**Title:** Upload a video with maximum-length caption including emojis  
**Requirement:** Caption length and encoding  
**Test Type:** Boundary/Edge Cases

**Steps:**
1. Upload valid video
2. Enter a caption totaling 2,200 characters including emojis
3. Tap “Post”

**Test Data:**
- Caption length: 2,200 characters (UTF-8)

**Expected Result:**
- Caption is saved correctly without truncation

**Priority:** Medium

---

## Test Case 9

**ID:** TC_UPLOAD_009  
**Title:** Upload a video with 30 hashtags using mixed casing
**Requirement:** Hashtag limit handling  
**Test Type:** Edge Case

**Steps:**
1. Upload valid video
2. Add exactly 30 hashtags with mixed capitalization
3. Tap “Post”

**Test Data:**
- Hashtags: 30 (e.g., #Test, #test, #TEST)

**Expected Result:**
- Video uploads successfully
- All hashtags are displayed correctly

**Priority:** Medium

---

## Test Case 10

**ID:** TC_UPLOAD_010  
**Title:** Detect and block partially corrupted video files
**Requirement:** Media integrity validation  
**Test Type:** Negative Case

**Steps:**
1. Select `corrupt.mp4`
2. Tap “Post”

**Test Data:**
- MP4 file with corrupted frames mid-stream

**Expected Result:**
- Upload fails during validation
- User receives clear error message

**Priority:** High
