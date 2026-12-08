---
description: "계정 설정"
sidebar_position: 1
---

import ConsoleLinkButton from '@site/src/components/ConsoleLinkButton';

# 계정 설정

계정 설정 메뉴에서는 **프로필 및 사업자 정보, 알림/수신 동의를 관리**할 수 있습니다.  
최고 관리자만 접근 가능한 메뉴입니다.  
진입 시 [본인 확인](#본인-확인-절차)이 필요합니다.  

<ConsoleLinkButton text="계정 설정 바로가기" href="https://console.thebackend.io/account/profile" feature="계정 설정" title="계정 설정" />

<img src="/img/docs/guide/account-setting/account-setting-01-overview.png" alt="계정 설정 화면" style={{border: "1px solid #dadde1"}} />

## 기본정보

| 항목 | 설명 |
| --- | --- |
| 아이디 | 가입한 이메일입니다. 변경할 수 없습니다. |
| 프로필 이미지 | 콘솔 상단에 표시되는 이미지입니다. |
| 소속명 | 회사 또는 팀 이름입니다. |
| 이름 | 최고 관리자 이름입니다. |
| 닉네임 | 콘솔에서 작성자로 표시되는 이름입니다. |
| 휴대폰 번호 | 연락처, 알림, SMS 2단계 인증에 함께 사용됩니다. 인증한 번호에는 `인증됨`이 표시됩니다.<ul style={{margin: "6px 0 0", paddingLeft: "1.2em"}}><li>`번호 변경`을 눌러 본인 확인 후 새 번호를 SMS로 인증하면 바꿀 수 있습니다.</li><li>저장하면 현재 기기를 제외한 다른 기기에서 로그아웃됩니다.</li><li>등록한 휴대폰 번호가 없다면 `번호 등록`을 눌러 등록합니다.</li></ul> |

## 사업자 정보

[결제 관리](./03-billing-setting.md)에서 청구서를 다운로드할 때 사용하는 정보입니다. 청구서의 공급받는 자 정보로 표시됩니다.  
사업자등록번호, 법인명, 사업장 주소, 담당자 이메일을 입력해야 청구서를 다운로드할 수 있습니다.  

| 항목 | 설명 |
| --- | --- |
| 사업자등록번호 / TAX No. | 사업자등록번호 또는 해외 사업자의 세금 번호 |
| 법인명 | 청구서에 표시할 법인명 |
| 사업장 주소 | 기본 주소, 나머지 주소, 우편번호 |
| 담당자 성명 | 청구서 담당자 이름 |
| 담당자 이메일 | 청구서 담당자 이메일 |


## 알림/수신 동의

서비스 알림과 마케팅 정보(이메일, SMS) 수신 여부를 설정할 수 있습니다.  

## 회원 탈퇴

기본정보의 `회원 탈퇴하기`를 눌러 회원 탈퇴를 진행할 수 있습니다.  

## 본인 확인 절차

계정 설정, 보안 설정, 관리자 계정 관리는 메뉴에 진입하려면 2단계 인증이 필요합니다.  

- 등록된 인증 앱 코드 또는 SMS 코드로 확인합니다.
- 한 번 확인하면 프로젝트 메뉴로 이동하기 전까지 추가로 확인하지 않습니다.

<img src="/img/docs/guide/account-setting/account-setting-03-verify.png" alt="본인 확인" style={{border: "1px solid #dadde1"}} />
