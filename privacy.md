---
title: 이블 슬레이어 개인정보처리방침 / Evil Slayer Privacy Policy
---

[English](#evil-slayer-privacy-policy) · [이전판 / Previous version (2026-12-06)](privacy-2026-12-06.html) · [2026-11-30](privacy-2026-11-30.html) · [2026-11-22](privacy-2026-11-22.html)

# 이블 슬레이어 개인정보처리방침

시행일: 2026-12-15 (이전판 2026-12-06)
운영자: parkjangwon (이하 "운영자")
문의: parkjangwon1205@gmail.com

이블 슬레이어(Evil Slayer, 이하 "게임")는 운영자가 따로 회원 가입을 받지 않는 싱글 플레이 게임입니다. 운영자는 회원 계정 서버를 두지 않지만, 아래에 적은 기능을 위해 Cloudflare에 운영자의 서버를 둡니다. 이 방침은 게임을 하면서 어떤 정보가 어디로 가는지 설명합니다.

## 1. 기기에 저장되는 정보

캐릭터, 아이템, 진행 상황, 설정은 이용자의 기기에 저장됩니다. 이 세이브의 사본 1벌이 8번의 세이브 백업으로 운영자의 서버에도 올라갑니다.

- 앱을 지우면 기기 안의 세이브도 함께 지워집니다.
- 알림(예: 자리 비움 보상 알림)은 기기 안에서만 예약되며 외부로 정보를 보내지 않습니다.

## 2. 구글 계정 연동과 클라우드 세이브 (Google Play 게임즈)

이용자가 Google Play 게임즈로 로그인하면 세이브가 이용자의 Google 계정(Google Play 게임즈 '저장된 게임')에 함께 저장됩니다. 다른 기기에서 같은 계정으로 이어서 할 수 있습니다.

- 처리되는 정보: Google Play 게임즈 플레이어 ID와 표시 이름, 세이브 내용(캐릭터·아이템·진행 상황)과 저장 시각
- 저장 위치: 이용자의 Google 계정. 운영자는 이 세이브를 열어 볼 수 없습니다.
- 연동은 설정 › 계정에서 끊을 수 있습니다. 클라우드에 남은 세이브는 Google Play 게임즈 앱 또는 Google 계정 설정에서 지울 수 있습니다.
- Google 개인정보처리방침: https://policies.google.com/privacy

## 3. 광고 (Google AdMob)

게임은 이용자가 직접 고를 때만 보상형 광고를 보여 줍니다. 광고는 Google AdMob이 제공하며, Google은 광고를 보여 주고 측정하기 위해 다음 정보를 처리할 수 있습니다.

- 광고 ID, 기기 정보(모델, OS 버전), IP 주소, 대략적인 위치, 광고를 본 기록과 누른 기록, 진단 정보

운영자는 이 정보를 받지 않습니다. 유럽 경제 지역, 영국, 스위스 등 동의가 필요한 지역에서는 광고를 보여 주기 전에 Google의 동의 화면이 뜹니다. 기기 설정에서 광고 ID를 재설정하거나 맞춤 광고를 끌 수 있습니다.

- Google이 파트너 앱의 정보를 사용하는 방식: https://policies.google.com/technologies/partner-sites

## 4. 인앱 구매

현재 게임에는 유료 상품이 없습니다. 나중에 생기면 결제는 Google Play가 처리하며, 운영자는 카드 번호 등 결제 정보를 받지 않습니다. 그때 이 방침을 미리 고쳐 알립니다.

## 5. 피드백 보내기

설정 › 일반 › 피드백 보내기를 누르면 게임 안에 제보 창이 열립니다. 이용자가 보내기를 눌렀을 때만 다음 내용이 운영자의 제보 서버로 전달됩니다.

- 이용자가 적은 글과 고른 종류
- 게임 화면 1장 (제보 창에서 끌 수 있습니다)
- 게임 버전, 기기 모델과 OS 버전, 화면 크기, 언어, 직업과 레벨, 사냥 중인 지역과 난이도
- 진단 정보: 설정 몇 가지, 캐릭터·계정 요약(레벨·가방 칸 수 등), 게임 기록(로그)의 마지막 부분
- 이 기기에서 처음 제보할 때 만든 무작위 번호. 서버에는 이 번호를 바꾼 값(해시)만 저장되며, 같은 기기에서 보낸 제보의 진행 상황을 보여 주고 너무 잦은 제보를 막는 데만 씁니다.

캐릭터 이름, Google 계정, 광고 ID는 보내지 않습니다.

- 공개: 글, 종류, 게임 버전, 기기, 직업과 레벨, 지역, 게임 화면은 공식 디스코드 서버의 버그 제보 게시판에 공개 글로 올라갑니다. 진단 정보와 무작위 번호는 공개되지 않습니다.
- 처리: 운영자는 제보를 분류하고 답하는 데 Anthropic의 Claude를 씁니다. 글과 진단 정보가 이 목적으로만 전달됩니다.
- 이용 목적: 버그 확인과 게임 개선, 제보에 대한 답변
- 보관 위치: Cloudflare(제보 서버), Discord(게시판 글)
- 보관 기간: 처리가 끝난 뒤 1년. 그 전에도 요청하면 지웁니다.

## 6. 영웅 공유

캐릭터 창 › 영웅 공유에서 [공유하기]나 [갱신]을 눌렀을 때만 다음 내용이 운영자의 서버로 전달됩니다.

- 캐릭터 이름, 직업, 레벨, 최고 균열 단계, 파라곤 단계, 전투력, 수련장에서 잰 초당 피해
- 입은 장비, 배운 스킬, 능력치, 데리고 다니는 사역마와 그 장비, 부적, 파라곤 배분
- 게임 버전과 게임 언어
- 5번과 같은 이 기기의 무작위 번호. 서버에는 해시만 저장되며, 같은 영웅의 공유를 갱신하고 너무 잦은 공유를 막는 데만 씁니다.

가방·창고·골드, Google 계정, 광고 ID, 기기 정보는 보내지 않습니다.

- 공개: 위 영웅 정보는 누구나 볼 수 있는 웹 페이지와 공식 디스코드 서버의 #영웅-자랑 게시판에 올라갑니다. 무작위 번호는 공개되지 않습니다.
- 좋아요: 웹 페이지에서 좋아요를 누르면 같은 사람이 여러 번 누르지 못하게 IP 주소를 바꾼 값(해시)과 브라우저 쿠키를 저장합니다.
- 이용 목적: 영웅 정보를 다른 이용자에게 보여 주기, 좋아요와 순위
- 보관 위치: Cloudflare(서버·웹 페이지), Discord(게시판 글)
- 보관 기간: 이용자가 [공유 지우기]를 누를 때까지. 누르면 웹 페이지와 게시판 글을 지웁니다.

## 7. 균열 순위

균열 순위에 참가하면(기본 꺼짐) 새 최고 기록으로 균열을 깰 때마다 다음 내용이 운영자의 서버로 전달됩니다.

- 캐릭터 이름, 직업, 레벨, 파라곤 단계, 하드코어 여부, 깬 균열 단계와 걸린 시간, 전투력, 영웅 공유 코드(공유했을 때만), 게임 버전
- 5번과 같은 이 기기의 무작위 번호. 서버에는 해시만 저장되며, 같은 영웅의 기록을 갱신하고 너무 잦은 전송을 막는 데만 씁니다.

Google 계정, 광고 ID, 기기 정보는 보내지 않습니다.

- 공개: 위 기록은 게임 안 균열 순위에 다른 이용자에게 보입니다. 무작위 번호는 공개되지 않습니다.
- 이용 목적: 시즌별 순위와 순위 보상
- 보관 위치: Cloudflare(서버)
- 보관 기간: 참가를 끌 때까지. 끄면 기록을 지웁니다.

## 8. 세이브 백업

업데이트 중 기기 세이브와 Google 클라우드 세이브가 서로 어긋나 진행 상황이 사라진 일이 있었습니다. 이를 막기 위해 게임은 30분마다, 그리고 앱을 내릴 때 세이브 사본을 운영자의 서버에 자동으로 올립니다. 기기와 Google 계정의 세이브가 모두 틀어져도 이 사본으로 되찾을 수 있습니다.

- 전달되는 정보: 세이브 전체(캐릭터, 아이템, 진행 상황, 설정)를 압축한 것, 캐릭터 이름·직업·레벨·최고 균열 단계 요약, 게임 버전, 복구 코드를 바꾼 값(해시)
- 복구 코드: 기기와 세이브 안에 있는 무작위 번호입니다. 서버에는 해시만 저장되며, 게임 안에서 사본을 불러오려면 이 코드가 있어야 합니다. 다른 이용자는 사본을 볼 수 없습니다.
- 운영자의 열람: 사본은 암호화되어 있지 않아, 운영자는 사본을 열어 볼 수 있습니다. 운영자는 세이브 문제 제보를 확인하거나 복구를 도울 때, 그리고 게임 개선을 위한 전체 합계(예: 기능을 쓴 횟수)를 낼 때만 사본을 봅니다.
- 너무 잦은 전송을 막기 위해 IP 주소를 바꾼 값(해시)을 하루 동안 씁니다.
- Google 계정, 광고 ID, 기기 정보는 보내지 않습니다.
- 공개: 공개하지 않습니다.
- 보관 위치: Cloudflare(서버)
- 보관 기간: 복구 코드마다 1벌만 두며, 새 세이브가 올라오면 바꿉니다. 지워 달라고 요청하면 지웁니다(설정의 세이브 백업 화면에 나오는 복구 코드를 알려 주세요).

## 9. 이블 배틀

이블 배틀에 사역마를 내보낼 때만 다음 내용이 운영자의 서버로 전달됩니다.

- 캐릭터 이름, 내보낸 사역마와 결속 단계, 장비 점수, 전투 성향, 사역마의 장비와 능력치
- 5번과 같은 이 기기의 무작위 번호. 서버에는 해시만 저장되며, 같은 참가를 바꾸고 너무 잦은 전송을 막는 데만 씁니다. 같은 목적으로 IP 주소를 바꾼 값(해시)도 씁니다.

Google 계정, 광고 ID, 기기 정보는 보내지 않습니다.

- 공개: 캐릭터 이름, 사역마, 점수와 순위, 사역마의 장비는 게임 안 이블 배틀 순위에서 다른 이용자에게 보입니다.
- 이용 목적: 매일 벌어지는 전투와 순위, 보상
- 보관 위치: Cloudflare(서버)
- 보관 기간: 전투 기록은 40회차, 사역마 장비는 15회차가 지나면 지웁니다.

## 10. 친구 초대

초대 코드를 만들거나 입력할 때 다음 내용이 운영자의 서버로 전달됩니다.

- 초대 코드, 5번과 같은 이 기기의 무작위 번호(해시만 저장), IP 주소를 바꾼 값(해시)
- 이용 목적: 초대 보상 지급, 자기 코드 입력과 부정 사용 막기
- 공개: 공개하지 않습니다.
- 보관 위치: Cloudflare(서버)
- 보관 기간: 초대 기능을 운영하는 동안. 요청하면 지웁니다.

## 11. 장비 자랑

장비 창에서 자랑하기를 눌렀을 때만 다음 내용이 운영자의 서버로 전달됩니다.

- 게임이 그린 장비 카드 그림, 장비 이름, 캐릭터 이름·직업·레벨, 게임 언어
- 5번과 같은 이 기기의 무작위 번호(해시만 저장), IP 주소를 바꾼 값(해시). 너무 잦은 전송을 막는 데만 씁니다.
- 처리: 올리기 전에 그림이 게임 장비 카드인지 Anthropic의 Claude가 한 번 확인합니다.
- 공개: 그림과 위 정보는 공식 디스코드 서버의 #아이템-자랑 채널에 공개 글로 올라갑니다.
- 보관 위치: Cloudflare(서버), Discord(채널 글)
- 보관 기간: 지워 달라고 요청할 때까지

## 12. 외부 링크

게임 안의 공식 디스코드 같은 링크는 외부 서비스로 연결됩니다. 그 서비스의 개인정보 처리는 각 서비스의 방침을 따릅니다.

## 13. 아동

게임은 만 13세 미만 아동을 대상으로 하지 않습니다. 운영자는 아동의 정보를 알면서 모으지 않습니다.

## 14. 이용자의 권리

이용자는 피드백으로 보낸 정보, 서버의 세이브 백업, 이블 배틀·초대·장비 자랑 기록을 열람, 정정, 삭제해 달라고 요청할 수 있습니다. 위 문의 주소로 연락하면 지체 없이 처리합니다. 기기와 Google 계정에 저장된 세이브는 이용자가 직접 지울 수 있습니다.

## 15. 방침의 변경

이 방침이 바뀌면 시행 7일 전에 이 페이지와 게임 공지로 알립니다.

---

# Evil Slayer Privacy Policy

Effective: 2026-12-15 (previous version 2026-12-06)
Developer: parkjangwon
Contact: parkjangwon1205@gmail.com

Evil Slayer ("the game") is a single-player game. The developer has no account system of its own, but runs a server on Cloudflare for the features listed below. This policy explains what information goes where.

## 1. Data kept on your device

Characters, items, progress and settings are stored on your device. One copy of this save is also uploaded to the developer's server by the save backup in section 8.

- Uninstalling the app deletes this data from the device.
- Notifications (for example, idle reward reminders) are scheduled on the device and send nothing out.

## 2. Google sign-in and cloud saves (Google Play Games)

If you sign in with Google Play Games, your save is also stored in your Google account (Google Play Games "Saved Games"), so you can continue on another device.

- Processed: your Google Play Games player ID and display name, the save contents (characters, items, progress) and save time
- Stored in: your Google account. The developer cannot open these saves.
- You can unlink in Settings › Account. Cloud saves can be deleted in the Google Play Games app or your Google account settings.
- Google Privacy Policy: https://policies.google.com/privacy

## 3. Ads (Google AdMob)

The game shows rewarded ads only when you choose to watch one. Ads are served by Google AdMob, which may process the advertising ID, device information (model, OS version), IP address, approximate location, ad views and clicks, and diagnostics to show and measure ads. The developer does not receive this data.

In regions that require consent (EEA, UK, Switzerland and others), Google's consent form appears before any ad. You can reset your advertising ID or turn off personalised ads in your device settings.

- How Google uses information from apps that use its services: https://policies.google.com/technologies/partner-sites

## 4. In-app purchases

The game currently sells nothing. If paid items are added later, payments will be handled by Google Play and the developer will never receive card details. This policy will be updated before that happens.

## 5. Sending feedback

Settings › General › Send feedback opens a report window inside the game. Only when you tap Send, the following goes to the developer's report server:

- What you write and the type you pick
- One screenshot of the game (you can turn it off in the report window)
- Game version, device model and OS version, screen size, language, class and level, and the current zone and difficulty
- Diagnostics: a few settings, a summary of your character and account (level, bag slots and the like), and the last lines of the game log
- A random number made the first time this device sends a report. The server stores only a hash of it, used to show the status of reports from this device and to limit how often reports can be sent.

Your character name, Google account and advertising ID are not sent.

- Public: your text, type, game version, device, class and level, zone and screenshot are posted publicly in the bug-report board of the official Discord server. Diagnostics and the random number are not public.
- Processing: the developer uses Anthropic's Claude to sort and answer reports. Your text and diagnostics are sent to it for that purpose only.
- Purpose: finding bugs, improving the game and answering reports
- Stored in: Cloudflare (report server) and Discord (board posts)
- Kept for: one year after the report is handled, or deleted sooner on request

## 6. Share Hero

Only when you tap [Share] or [Update] in Character › Share Hero, the following goes to the developer's server:

- Character name, class, level, deepest rift tier, Paragon level, power and the damage per second measured at the training ground
- Worn gear, learned skills, attributes, your active familiar and its gear, talismans and Paragon allocation
- Game version and game language
- The same random device number as in section 5. The server stores only a hash of it, used to update the same hero's share and to limit how often you can share.

Your bag, stash, gold, Google account, advertising ID and device details are not sent.

- Public: the hero information above appears on a public web page and in the #영웅-자랑 board of the official Discord server. The random number is not public.
- Likes: when you like a hero on the web page, a hash of your IP address and a browser cookie are stored so the same person can't like it many times.
- Purpose: showing heroes to other players, likes and rankings
- Stored in: Cloudflare (server and web page) and Discord (board posts)
- Kept until: you tap [Remove share], which deletes the web page and the board post.

## 7. Rift ranking

If you join the rift ranking (off by default), each time you clear a rift with a new best record the following goes to the developer's server:

- Character name, class, level, Paragon level, hardcore or not, the rift tier cleared and the time it took, power, your Share Hero code (only if you shared), game version
- The same random device number as in section 5. The server stores only a hash of it, used to update the same hero's record and to limit how often records are sent.

Your Google account, advertising ID and device details are not sent.

- Public: the record is shown to other players in the in-game rift ranking. The random number is not public.
- Purpose: seasonal rankings and ranking rewards
- Stored in: Cloudflare (server)
- Kept until: you turn ranking off, which deletes your records.

## 8. Save backup

During an update, device saves and Google cloud saves once fell out of step and some players lost progress. To guard against this, the game automatically uploads a copy of your save to the developer's server every 30 minutes and when the app goes to the background. If both the device save and the Google save go wrong, the copy can bring your progress back.

- What is sent: the whole save (characters, items, progress, settings), compressed; a summary of character names, classes, levels and best rift tiers; the game version; a hash of your recovery code
- Recovery code: a random number kept on your device and inside your save. The server stores only its hash, and the code is needed to load the copy in the game. Other players cannot see the copy.
- Developer access: the copy is not encrypted, so the developer can open it. The developer looks at copies only to check save problem reports, to help with recovery, and to produce overall totals for improving the game (for example, how many times a feature was used).
- A hash of your IP address is used for one day to limit how often saves are sent.
- Your Google account, advertising ID and device details are not sent.
- Public: no.
- Stored in: Cloudflare (server)
- Kept: one copy per recovery code, replaced when a newer save arrives. Deleted on request (send the recovery code shown under Settings › Save backups).

## 9. Evil Battle

Only when you send a familiar into Evil Battle, the following goes to the developer's server:

- Character name, the familiar and its bond level, gear score, battle stance, the familiar's gear and stats
- The same random device number as in section 5. The server stores only a hash of it, used to update your entry and to limit how often entries are sent. A hash of your IP address is used for the same purpose.

Your Google account, advertising ID and device details are not sent.

- Public: character name, familiar, points and rank, and the familiar's gear are shown to other players in the in-game Evil Battle ranking.
- Purpose: the daily battle, rankings and rewards
- Stored in: Cloudflare (server)
- Kept: battle records are deleted after 40 rounds, familiar gear after 15 rounds.

## 10. Friend invites

When you create or enter an invite code, the following goes to the developer's server:

- The invite code, the same random device number as in section 5 (stored only as a hash), a hash of your IP address
- Purpose: giving invite rewards and stopping self-invites and abuse
- Public: no.
- Stored in: Cloudflare (server)
- Kept: while the invite feature runs. Deleted on request.

## 11. Item brag

Only when you tap Brag on an item, the following goes to the developer's server:

- The item card picture drawn by the game, the item name, character name, class and level, game language
- The same random device number as in section 5 (stored only as a hash) and a hash of your IP address, used only to limit how often you can post
- Processing: before posting, Anthropic's Claude checks once that the picture is a game item card.
- Public: the picture and the details above are posted publicly in the #아이템-자랑 (item brag) channel of the official Discord server.
- Stored in: Cloudflare (server) and Discord (channel post)
- Kept: until you ask for deletion

## 12. External links

Links in the game, such as the official Discord, lead to outside services that follow their own privacy policies.

## 13. Children

The game is not directed at children under 13, and the developer does not knowingly collect their information.

## 14. Your rights

You can ask to see, correct or delete feedback you sent, your server save backup, and your Evil Battle, invite and item brag records by writing to the contact address above. Saves on your device or in your Google account can be deleted by you at any time.

## 15. Changes

Changes to this policy will be posted here and announced in the game at least 7 days before they take effect.
