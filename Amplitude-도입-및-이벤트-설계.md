<h2>1. 도입 배경 및 목적</h2>
<h3>1.1 잉듀 서비스 개요</h3>
<p>잉듀는 AI를 활용해 영어 독해 학습 콘텐츠를 생성하는 서비스이다.</p>
<p>하나의 학습 콘텐츠는 두 개의 파트(initial, complete)로 구성되며, 각 파트는 약 900자 분량의 지문과 2개의 퀴즈로 이루어져 있다.</p>
<p>LLM을 이용해 콘텐츠를 생성하기 때문에 각 파트 생성에는 약 1분 정도의 시간이 소요된다.</p>
<p>만약 두 개의 파트를 모두 생성한 뒤 학습을 시작하도록 하면 사용자는 약 2분의 대기 시간을 경험하게 된다. 이러한 대기 시간은 학습 시작 전 이탈률을 증가시킬 가능성이 있다고 판단하였다.</p>
<p>따라서 다음과 같은 학습 흐름을 설계하였다.</p>
<ul>
<li>initial(part1) 생성 완료 후 학습 시작</li>
<li>사용자가 initial을 학습하는 동안 complete(part2)를 백그라운드에서 생성</li>
</ul>
<p>또한 initial 생성에도 약 1분의 대기 시간이 발생하기 때문에, 해당 대기 시간 동안 이탈을 방지할 수 있도록 구동사 학습 모달을 제공하였다.</p>
<h3>1.2 도입 배경</h3>
<p>위와 같이 잉듀 서비스에는 콘텐츠 생성 과정에서 발생하는 대기 시간이 존재하며, 이는 사용자 이탈로 이어질 가능성이 있다.</p>
<p>이에 따라 대기 시간을 완화하기 위한 학습 흐름 설계와 UX 장치(ex: 구동사 학습 모달)를 도입하였지만, 이러한 설계가 실제 사용자 행동에서 이탈 감소에 효과가 있는지 검증할 필요가 있다.</p>
<p>따라서 초기 사용자들의 실제 이용 행태를 분석하고, 이후 서비스 개선의 근거를 마련하기 위해 Amplitude를 도입하였다.</p>
<h3>1.3 핵심 질문 (Key Questions)</h3>
<ul>
<li>사용자가 잉듀를 생성한 이후 실제로 학습을 끝까지 완료하는가?</li>
<li>AI 콘텐츠 생성 과정에서 대기 시간 동안 이탈이 발생하는가?</li>
<li>학습 흐름 중 어떤 단계에서 Drop-off가 발생하는가?</li>
<li>initial 학습 도중 complete 생성 여부가 이후 학습 완료율에 영향을 미치는가?</li>
<li>대기 시간 UX 장치(예: 구동사 학습 모달)가 이탈 방지에 실제로 기여하는가?</li>
</ul>
<hr>
<h2>2. 퍼널 설계 (Funnel Analysis)</h2>
<p>퍼널(Funnel)은 ‘깔때기’를 의미하며, 사용자가 특정 목표(전환)에 도달하기까지 거치는 일련의 단계별 행동 흐름을 분석하는 방법이다. 잉듀 서비스에서는 사용자가 콘텐츠를 생성한 뒤 실제로 학습을 끝까지 완료하는지를 전환 목표로 설정하였다.</p>
<h3>2.1 신규 생성 및 대기 이탈 분석</h3>
<p>잉듀 콘텐츠 생성 과정에서는 LLM을 이용한 콘텐츠 생성으로 인해 일정한 대기 시간이 발생한다. 이 구간에서 사용자가 학습을 시작하기 전에 이탈하는지를 확인하기 위해 생성 시작부터 학습 진입까지의 퍼널을 구성하였다.</p>
<p><strong>Funnel Steps</strong></p>
<ol>
<li><code>engdu_create_click</code></li>
<li><code>wait_modal_view</code></li>
<li><code>initial_generate_success</code></li>
<li><code>learning_start_click</code></li>
</ol>
<p><strong>분석 포인트</strong></p>
<ul>
<li><code>wait_modal_view</code> → <code>initial_generate_success</code> 구간은 사용자가 콘텐츠 생성을 기다리는 순수 대기 시간 구간이다. 해당 구간에서 발생하는 Drop-off를 통해 콘텐츠 생성 대기 시간이 실제 사용자 이탈로 이어지는지 확인한다.</li>
</ul>
<h3>2.2 단계별 학습 완주 분석</h3>
<p>사용자가 학습을 시작한 이후 실제로 학습을 끝까지 완료하는지, 그리고 학습 과정 중 어느 단계에서 이탈이 발생하는지를 확인하기 위해 단계별 학습 퍼널을 구성하였다.</p>
<p><strong>Funnel Steps</strong></p>
<ol>
<li><code>learning_start_click</code></li>
<li><code>quiz_submit_answer</code> (Filter: <code>quiz_index = 1</code>, <code>is_correct = True</code>)</li>
<li><code>quiz_submit_answer</code> (Filter: <code>quiz_index = 2</code>, <code>is_correct = True</code>)</li>
<li><code>quiz_submit_answer</code> (Filter: <code>quiz_index = 3</code>, <code>is_correct = True</code>)</li>
<li><code>quiz_submit_answer</code> (Filter: <code>quiz_index = 4</code>, <code>is_correct = True</code>)</li>
</ol>
<p><strong>분석 포인트</strong></p>
<ul>
<li>각 퀴즈 단계별 전환율을 통해 학습 흐름 중 어떤 단계에서 가장 많은 Drop-off가 발생하는지 확인한다.</li>
<li>특히 <code>quiz_index = 2</code> 이후는 part1 학습이 종료되는 시점이므로, 이 시점에서 part2 생성 완료 여부(<code>is_complete_ready</code>)가 이후 학습 진행에 영향을 주는지 분석한다.</li>
<li>이를 통해 complete(part2) 생성 지연이 실제 학습 이탈에 영향을 미치는지 검증한다.</li>
</ul>
<hr>
<h2>3. 이벤트 텍소노미 (Event Taxonomy)</h2>
<p>앞서 정의한 퍼널 분석을 수행하기 위해 사용자 행동을 이벤트 단위로 정의하였다.</p>
<h3>3.1 이벤트 설계 원칙</h3>
<p>이벤트는 다음 기준에 따라 설계하였다.</p>
<ul>
<li>일반적으로 <code>[대상/맥락]_[액션]</code> 또는 <code>[명사]_[동사]</code> 패턴을 따른다.</li>
<li>이벤트명과 속성명 모두 snake case를 사용한다.(모두 소문자이며, 단어 사이를 언더바 <code>_</code>로 연결한다.)</li>
</ul>
<h3>3.2 콘텐츠 생성 및 학습 흐름 이벤트</h3>
<p>콘텐츠 생성과 학습 시작까지의 사용자 흐름을 추적하기 위해 다음 이벤트를 정의하였다.</p>

Event Name | Description | 주요 Property
-- | -- | --
engdu_modal_open | '새 잉듀 만들기' 모달이 사용자에게 노출된 시점 |  
engdu_create_click | 사용자가 새로운 잉듀 콘텐츠 생성을 요청한 시점 | engdu_type, topic_length
wait_modal_view | 콘텐츠 생성 대기 모달이 사용자에게 노출된 시점 | engdu_id
initial_generate_success | initial(part1) 콘텐츠 생성이 완료된 시점 | wait_duration_sec, viewed_verb_count
learning_start_click | 사용자가 학습을 시작한 시점 | wait_after_ready_sec

