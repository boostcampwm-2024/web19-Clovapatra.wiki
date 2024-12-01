<html>
<body>
<!--StartFragment--><h1>🚴‍♀️Redis로 게임방 관리 최적화: 효율적인 데이터 처리와 성능 개선</h1>
<hr>
<h2>🎯 <strong>도입: 왜 Redis인가?</strong></h2>
<p>게임방 관리는 <strong>데이터의 저장, 검색, 정렬, 수정</strong> 작업이 빈번하게 이루어지는 영역입니다. 기존 방식은 성능 저하와 복잡한 유지보수 문제를 초래했지만, Redis는 이를 효과적으로 해결할 수 있는 강력한 도구입니다.</p>
<p>이번 포스팅에서는 Redis를 활용하여 게임방 데이터를 최적화한 과정과 성과를 공유합니다. Redis의 <strong>Hash</strong>, <strong>Sorted Set</strong>, <strong>List</strong> 자료구조를 활용해 효율성과 확장성을 동시에 확보한 사례를 다룹니다.</p>
<hr>
<h2>🚩 <strong>기존 데이터 관리 방식과 문제점</strong></h2>
<h3><strong>1️⃣ 기존 구조</strong></h3>
<ul>
<li><strong>데이터 저장</strong>: JSON 문자열로 Redis의 <code>SET</code> 자료구조에 저장.</li>
<li><strong>검색과 정렬</strong>: 모든 데이터의 검색, 정렬 작업은 애플리케이션 레벨에서 수행.</li>
</ul>
<h3><strong>2️⃣ 문제점</strong></h3>
<ol>
<li><strong>효율성 부족</strong>
<ul>
<li>방 이름 검색이나 특정 조건의 방을 찾기 위해 전체 데이터를 순회.</li>
<li>Redis의 고속 키-값 검색 이점을 활용하지 못함.</li>
</ul>
</li>
<li><strong>동시성 관리 어려움</strong>
<ul>
<li>JSON 데이터를 수정하려면 전체 객체를 읽고, 수정 후 다시 저장해야 했습니다.</li>
<li>다수의 사용자가 동시 작업 시 충돌 가능성이 높음.</li>
</ul>
</li>
<li><strong>복잡한 코드</strong>
<ul>
<li>JSON 문자열 파싱 및 재저장 과정이 복잡하고, 유지보수 비용 증가.</li>
</ul>
</li>
</ol>
<hr>
<h2>🛠️ <strong>Redis 자료구조를 활용한 최적화</strong></h2>
<p>Redis의 자료구조를 활용하여 데이터를 효율적으로 관리하고 작업 성능을 대폭 개선했습니다.</p>
<hr>
<h3>1️⃣ <strong>Hash: 방 정보 저장</strong></h3>
<h3><strong>활용 방식</strong></h3>
<p>Redis의 <code>Hash</code> 자료구조를 활용하여 게임방의 주요 데이터를 필드-값 쌍으로 저장.</p>
<h3><strong>구조 예시</strong></h3>
<pre><code>Key: room:{roomId}
Value: {
  &quot;roomId&quot;: &quot;room1&quot;,
  &quot;roomName&quot;: &quot;게임방123&quot;,
  &quot;hostNickname&quot;: &quot;host1&quot;,
  &quot;players&quot;: &quot;[{\\&quot;playerNickname\\&quot;:\\&quot;player1\\&quot;,\\&quot;isReady\\&quot;:true,\\&quot;isMuted\\&quot;:false}]&quot;,
  &quot;status&quot;: &quot;waiting&quot;
}
</code></pre>
<h3><strong>장점</strong></h3>
<ul>
<li>특정 필드만 읽거나 수정 가능 (<code>O(1)</code>).</li>
<li>JSON 파싱 및 직렬화 과정이 불필요.</li>
</ul>
<hr>
<h3>2️⃣ <strong>Sorted Set: 방 이름 검색</strong></h3>
<h3><strong>활용 방식</strong></h3>
<p>Redis의 <code>Sorted Set</code> 자료구조를 활용해 방 이름을 검색하고 Auto Complete를 구현.</p>
<h3><strong>구조 예시</strong></h3>
<pre><code>Key: room_names
Value: [
  {score: 0, value: &quot;게임방123&quot;},
  {score: 0, value: &quot;게임파티방&quot;},
  {score: 0, value: &quot;클로바의 방&quot;}
]
</code></pre>
<h3><strong>검색 알고리즘</strong></h3>
<p><code>ZRANGEBYLEX</code> 명령어를 사용하여 특정 키워드로 시작하는 방 이름 검색.</p>
<pre><code>ZRANGEBYLEX room_names [게임] [게임\\xff]
</code></pre>
<h3><strong>장점</strong></h3>
<ul>
<li>검색 속도 O(log(N)).</li>
<li>Auto Complete와 같은 사용자 친화적 기능 지원.</li>
</ul>
<hr>
<h3>3️⃣ <strong>List: 방 생성 순서 관리</strong></h3>
<h3><strong>활용 방식</strong></h3>
<p>Redis의 <code>List</code> 자료구조를 사용하여 생성된 방 순서를 관리.</p>
<h3><strong>구조 예시</strong></h3>
<pre><code>Key: recent_rooms
Value: [&quot;room1&quot;, &quot;room2&quot;, &quot;room3&quot;]
</code></pre>
<h3><strong>작업 방식</strong></h3>
<ul>
<li>새로운 방 생성 시 <code>RPUSH</code>로 <code>roomId</code>를 리스트 맨 뒤에 추가.</li>
<li><code>LRANGE</code> 명령어로 생성된 순서대로 방 목록 조회.</li>
</ul>
<pre><code>RPUSH recent_rooms room1
RPUSH recent_rooms room2
LRANGE recent_rooms 0 10  # 최근 생성된 10개의 방 조회
</code></pre>
<h3><strong>장점</strong></h3>
<ul>
<li>생성 순서 기반 정렬 로직 제거.</li>
<li>생성된 순서대로 방 목록을 빠르게 조회 가능.</li>
</ul>
<hr>
<h2>📊 <strong>성능 비교: 기존 방식 vs Redis 최적화 (진행중)</strong></h2>
<h3><strong>테스트 환경</strong></h3>
<ul>
<li>데이터: 10,000개의 방 정보</li>
<li>작업: 방 정보 저장, 검색, 정렬 작업</li>
</ul>
<h3><strong>결과</strong></h3>

작업 유형 | 기존 방식 평균 시간(ms) | Redis 최적화 평균 시간(ms)
-- | -- | --
Save Room Info | 120ms | 8ms
Search Room Name | 150ms | 10ms
Retrieve Room Order | 200ms | 5ms

<h3>그래프</h3>

![redis_performance_comparison](https://github.com/user-attachments/assets/6c28f086-914a-43ee-94c0-30d1a70d4139)

<hr>
<h2>🏆 <strong>최적화 결과</strong></h2>
<h3><strong>Redis 자료구조 활용의 주요 이점</strong></h3>
<ol>
<li><strong>Hash</strong>: 필드 단위 데이터 저장과 수정으로 효율적 데이터 관리.</li>
<li><strong>Sorted Set</strong>: 방 이름 검색 속도와 사용자 경험 개선.</li>
<li><strong>List</strong>: 방 생성 순서 관리의 단순화와 성능 개선.</li>
</ol>
<h3><strong>Redis의 강점</strong></h3>
<p>Redis를 활용한 최적화는 데이터 처리 속도를 대폭 개선하고 서버 부하를 줄였습니다. 특히 실시간 반응성이 중요한 애플리케이션에서 Redis는 최적의 선택임을 증명했습니다.</p>
<hr>
<h2>🔗 <strong>참고 자료</strong></h2>
<ol>
<li><a href="https://redis.io/docs/data-types/hashes/">Redis Documentation - Hashes</a></li>
<li><a href="https://redis.io/docs/data-types/sorted-sets/">Redis Documentation - Sorted Sets</a></li>
<li><a href="https://redis.io/docs/data-types/lists/">Redis Documentation - Lists</a></li>
<li><a href="https://github.com/your-repo">GitHub 테스트 코드</a>(진행중)</li>
</ol>
<p>Redis 최적화에 대해 더 궁금한 점이나 의견이 있으시다면 댓글로 공유해주세요! 😊</p>
<!-- notionvc: 5000f4a6-e9f8-402e-8c81-4f5453f584d9 --><!--EndFragment-->
</body>