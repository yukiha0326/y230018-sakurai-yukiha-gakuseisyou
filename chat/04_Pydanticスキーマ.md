# Pydanticスキーマ設計

## Student関連スキーマ

### StudentBase（共通基底）
学生情報の基本的なフィールドを定義した共通の基底スキーマです。

**含まれるフィールド:**
- student_id: 学生の学籍番号（一意の識別子として使用）
- name: 学生の氏名
- department: 学生の所属学科
- grade: 学生の学年

### StudentCreate（登録用）
学生を新規登録する際に使用するスキーマです。
StudentBaseと同じフィールドを持ちます。

### StudentUpdate（更新用）
学生情報を更新する際に使用するスキーマです。
すべてのフィールドが任意（更新しない場合は指定不要）です。

**含まれるフィールド:**
- name: 学生の氏名（任意）
- department: 学生の所属学科（任意）
- grade: 学生の学年（任意）

### Student（レスポンス用）
学生情報の取得時にAPIが返すスキーマです。
StudentBaseに加えて、データベース固有の情報が含まれます。

**追加フィールド:**
- id: データベース上の自動採番ID
- created_at: データの作成日時
- updated_at: データの最終更新日時

## Attendance関連スキーマ

### AttendanceBase（共通基底）
入退室記録の基本的なフィールドを定義した共通の基底スキーマです。

**含まれるフィールド:**
- student_id: 入退室を行う学生の学籍番号
- timestamp: 入退室の発生時刻（省略時は現在時刻）
- action: 入退室の種類（'enter'または'exit'のみ許可）

### AttendanceCreate（記録作成用）
入退室記録を新規作成する際に使用するスキーマです。
AttendanceBaseと同じフィールドを持ちます。

### Attendance（レスポンス用）
入退室記録の取得時にAPIが返すスキーマです。
AttendanceBaseに加えて、データベース固有の情報が含まれます。

**追加フィールド:**
- id: データベース上の自動採番ID
- created_at: 記録の作成日時

### CurrentStatus（在室状況用）
現在の在室状況を取得する際にAPIが返すスキーマです。

**含まれるフィールド:**
- student_id: 学生の学籍番号
- name: 学生の氏名
- status: 現在の在室状況（'present'または'absent'）
- last_action: 最後の入退室アクション（'enter'または'exit'）
- last_timestamp: 最後の入退室時刻

## CoreTime関連スキーマ

### CoreTimeBase（共通基底）
コアタイム設定の基本的なフィールドを定義した共通の基底スキーマです。

**含まれるフィールド:**
- student_id: コアタイムを設定する学生の学籍番号
- start_time: コアタイムの開始時刻
- end_time: コアタイムの終了時刻

### CoreTimeCreate（作成用）
コアタイム設定を新規作成する際に使用するスキーマです。
CoreTimeBaseと同じフィールドを持ちます。

### CoreTimeUpdate（更新用）
コアタイム設定を更新する際に使用するスキーマです。
CoreTimeBaseと同じフィールドを持ちます。

### CoreTime（レスポンス用）
コアタイム設定の取得時にAPIが返すスキーマです。
CoreTimeBaseに加えて、データベース固有の情報が含まれます。

**追加フィールド:**
- id: データベース上の自動採番ID
- created_at: データの作成日時
- updated_at: データの最終更新日時

### CoreTimeViolation（違反情報用）
コアタイム違反が発生した際の詳細情報を表すスキーマです。

**含まれるフィールド:**
- student_id: 違反した学生の学籍番号
- name: 学生の氏名
- violation_date: 違反が発生した日時
- expected_start: 期待されるコアタイム開始時刻
- expected_end: 期待されるコアタイム終了時刻
- actual_action: 実際に行われたアクション
- actual_time: 実際に行われた時刻

### CoreTimeCheckResponse（チェック結果用）
コアタイム違反チェックの結果をまとめて返すスキーマです。

**含まれるフィールド:**
- period: チェック対象とした期間
- total_students: チェック対象の学生数
- violations_count: 違反が検出された学生数
- violations: 各違反の詳細情報リスト

## スキーマ設計の特徴

### 役割分担の明確化
- Base: 共通の基本フィールド
- Create: 新規作成時の入力
- Update: 更新時の入力（フィールドが任意）
- Response: APIからの出力

### 詳細な説明の付与
- すべてのフィールドにdescriptionを付与
- AIエージェントが理解しやすい日本語表現
- フィールドの意味と制約を明確に記述

### バリデーションの活用
- actionフィールドは'entered'または'exit'のみ許可
- 更新用スキーマではすべてのフィールドを任意設定
- 必須フィールドと任意フィールドを明確に区別

### データベース連携
- Responseスキーマにはデータベース固有のフィールドを含む
- from_attributes設定により、SQLAlchemyモデルからの変換が可能
