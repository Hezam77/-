# RP05 – نصوص جاهزة للصق (سيناريو C: School trip)

## 2.2 أسطر الاختبار في test_rules.py
أضف سطرين في LIMIT_CASES:
```python
((44, 10), "booked"),        # TC1
((45, 10), "waiting_list"),  # TC2
```
وسطرين في SPECIAL_CASES:
```python
((False, 47), "held"),       # TC3
((False, 48), "cancelled"),  # TC4
```
(الترتيب: booked_seats ثم days_before_trip / has_consent ثم hours_since_booking)

## 2.3–2.4 الخطأ
افتح booking_status في rules.py. الغالب أن الخطأ في شرط الـ 48 ساعة (استخدام `>` بدل `>=`، أو الرقم غلط).
عند 48 لازم تطلع "cancelled". غيّر هذا السطر فقط. أرسل لي rules.py وأتأكد لك.

## 3.5 Bug issue (Label: bug)
Title: booking_status gives "held" at exactly 48 hours
- Test case: TC4 – booking_status(False, 48)
- Wrong line: (اكتب السطر من rules.py)
- Expected result: "cancelled"
- Actual result: "held"

## 3.6 الإصلاح
- Commit message: `Fix: cancel booking without consent at exactly 48 hours`
- في وصف الـ Pull Request: `Closes #1` (غيّر الرقم لرقم الـ issue)

## 3.2 أمثلة رسائل commit
- Add TC1 and TC2 to LIMIT_CASES
- Add TC3 and TC4 to SPECIAL_CASES
- Fix: cancel booking without consent at exactly 48 hours
- Update README with About and How to use it
- Add team section to README
- Add how to add a change to README

## 3.4 تعليقات المراجعة (اثنان على الأقل)
- Suggestion: Please add a comment above TC4 because it tests the exact 48 hour boundary.
- Question: Should TC2 also test 46 booked seats, because it shows the bus is still not full?
- Must fix: The commit message must say what changed, because "update" is not clear.

## 3.7 Release v1.0.0 (Draft a new release)
Release notes: First version. Booking rules tested, the 48 hour consent bug fixed, README added.

## 4.1 README.md (اترك سطر فاضي بين كل سطر)

### About
School trip booking rules check seats, booking deadline and parent consent for school trips, for students and teachers.

### How to use it
1. Open the trip list.

2. Press Book.

3. Check that your booking says booked, waiting_list or held.

### How to add a change
1. Create a branch from an issue with your name.

2. Open a pull request and fill in the template.

3. Ask a teammate to review and approve, then merge.

### Team
- Hazzam bin Qarmala – Product Owner, Software Developer, QA Tester and QA Engineer (individual project)

## ملاحظة: المشروع فردي
- اللي يوافق (approve) على الـ pull requests لازم يكون شخص ثاني. اطلب من المعلم يسمح لك، أو أضف زميل/قريب كـ Collaborator ليوافق ويكتب تعليقات المراجعة.
- لا تدمج طلبك بنفسك قبل ما توافق عليه شخص ثاني.
