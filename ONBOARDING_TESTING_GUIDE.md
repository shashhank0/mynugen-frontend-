# Onboarding System Testing Guide

## Database Schema Cleanup Completion

All 5 steps of the database cleanup have been successfully completed:

### Step 1: Schema Cleanup ✓
- Dropped unused `section_1_profile_info` column
- Renamed 13 section columns to fix numbering:
  - section_2 → section_1_college_preferences
  - section_3 → section_2_academic_info
  - section_4 → section_3_test_scores
  - section_5 → section_4_extracurriculars
  - section_6 → section_5_leadership_roles
  - section_7 → section_6_awards
  - section_8 → section_7_activities
  - section_9 → section_8_volunteering_jobs
  - section_10 → section_9_recommendations
  - section_11 → section_10_academic_fit
  - section_12 → section_11_demonstrated_interest
  - section_13 → section_12_personal_narrative
  - section_14 → section_13_essays
  - section_15 → section_14_background_challenges

### Step 2: Save Functions Updated ✓
All 16 save functions updated with correct column names:
- saveStudentProfile()
- saveCollegePreferences()
- saveAcademicInfo()
- saveTestScores()
- saveActivities()
- saveLeadershipRoles()
- saveAwards()
- saveVolunteeringJobs()
- saveRecommendations()
- saveAcademicFit()
- saveDemonstratedInterest()
- savePersonalNarrative()
- saveEssays()
- saveBackgroundChallenges()
- saveCounsellingContext()
- saveStudentColleges()

### Step 3: Imports & Function Calls Verified ✓
- All imports in `/app/onboard/page.tsx` are correct
- All switch cases (0-14) map to correct save functions
- Progress tracking properly implemented

### Step 4: Testing Instructions

Test the following sections in order:

#### Section 0: Basic Info
- Fill name, email, DOB, school info
- Click Next
- Verify saves to `student_profiles` table
- Check console for success log

#### Sections 1-14: Progressive Sections
For each section:
1. Fill in the form fields
2. Click Next to save
3. Check Supabase Table Editor for the section column
4. Verify data appears as JSON in correct column
5. Confirm progress percentage updates

Expected columns to populate:
- section_1_college_preferences (JSON)
- section_2_academic_info (JSON)
- section_3_test_scores (JSON)
- section_4_extracurriculars (JSON)
- section_5_leadership_roles (JSON)
- section_6_awards (JSON)
- section_7_activities (JSON)
- section_8_volunteering_jobs (JSON)
- section_9_recommendations (JSON)
- section_10_academic_fit (JSON)
- section_11_demonstrated_interest (JSON)
- section_12_personal_narrative (JSON)
- section_13_essays (JSON)
- section_14_background_challenges (JSON)

### Step 5: Final Schema Reference

**student_onboarding_data table columns:**
- user_id (FK reference, no longer to auth.users)
- created_at
- updated_at
- progress_percentage (0-100)
- section_1_college_preferences (JSONB)
- section_2_academic_info (JSONB)
- section_3_test_scores (JSONB)
- section_4_extracurriculars (JSONB)
- section_5_leadership_roles (JSONB)
- section_6_awards (JSONB)
- section_7_activities (JSONB)
- section_8_volunteering_jobs (JSONB)
- section_9_recommendations (JSONB)
- section_10_academic_fit (JSONB)
- section_11_demonstrated_interest (JSONB)
- section_12_personal_narrative (JSONB)
- section_13_essays (JSONB)
- section_14_background_challenges (JSONB)

## Key Improvements
1. Eliminated NULL columns - no more unused `section_1_profile_info`
2. Fixed numbering mismatch - UI sections now match database column names
3. Centralized progress tracking - single `progress_percentage` source of truth
4. Cleaner codebase - no duplicate data in student_profiles and student_onboarding_data
5. Type-safe saves - each section save function maps to exact column

## Verification Checklist
- [ ] All 14 sections save without errors
- [ ] Each section data appears in correct database column
- [ ] Progress percentage updates after each section
- [ ] No "column not found" errors in browser console
- [ ] Previous section data persists when navigating forward/backward
- [ ] All JSON data is properly structured and stored
