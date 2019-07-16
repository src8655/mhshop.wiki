### 작업계획


<table>
    <tr>
        <th rowspan="2">번호</th>
        <th rowspan="2">API목록</th>
        <th rowspan="2">URL</th>
        <th>예상<br />일정</th>
        <th>예상<br />소요<br />시간</th>
        <th rowspan="2">작업<br />결과서</th>
    </tr>
    <tr>
        <th>개발<br />일정</th>
        <th>개발<br />시간</th>
    </tr>
    <tr>
        <td rowspan="2">1</td>
        <td rowspan="2">ID 중복확인 API</td>
        <td rowspan="2">/member/join/idcheck/{id}</td>
        <td>07.15</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.15</td>
        <td>30min</td>
    </tr>
    <tr>
        <td rowspan="2">2</td>
        <td rowspan="2">회원가입 API</td>
        <td rowspan="2">/member/join</td>
        <td>07.15</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.15</td>
        <td>30min</td>
    </tr>
    <tr>
        <td rowspan="2">3</td>
        <td rowspan="2">로그인 API</td>
        <td rowspan="2">/member/login</td>
        <td>07.15</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.15</td>
        <td>30min</td>
    </tr>
    <tr>
        <td rowspan="2">4</td>
        <td rowspan="2">회원 리스트 API</td>
        <td rowspan="2">/admin/member/list</td>
        <td>07.15</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.15</td>
        <td>30min</td>
    </tr>
    <tr>
        <td rowspan="2">5</td>
        <td rowspan="2">회원 상세보기 API</td>
        <td rowspan="2">/admin/member/view/{id}</td>
        <td>07.16</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>20min</td>
    </tr>
    <tr>
        <td rowspan="2">6</td>
        <td rowspan="2">회원 삭제 API</td>
        <td rowspan="2">/admin/member/{id}</td>
        <td>07.16</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>15min</td>
    </tr>
    <tr>
        <th colspan="6">여기까지 미리 구현했었던 부분</th>
    </tr>
    <tr>
        <td rowspan="2">7</td>
        <td rowspan="2">카테고리 등록 API</td>
        <td rowspan="2">/admin/category</td>
        <td>07.16</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>30min</td>
    </tr>
    <tr>
        <td rowspan="3">8</td>
        <td rowspan="2">카테고리 리스트 API</td>
        <td rowspan="2">/admin/category/list</td>
        <td>07.16</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>1h</td>
    </tr>
    <tr><td colspan="5">테스트시 테스트DB 초기화하는 부분을 수정하면서 지연되었음</td></tr>
    <tr>
        <td rowspan="2">9</td>
        <td rowspan="2">카테고리 수정 API</td>
        <td rowspan="2">/admin/category/{no}/{name}</td>
        <td>07.16</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>15min</td>
    </tr>
    <tr>
        <td rowspan="2">10</td>
        <td rowspan="2">카테고리 삭제 API</td>
        <td rowspan="2">/admin/category/{no}</td>
        <td>07.16</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>20min</td>
    </tr>
    <tr>
        <td rowspan="3">11</td>
        <td rowspan="2">주문 리스트 API</td>
        <td rowspan="2">/admin/orders/list</td>
        <td>07.16</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>40min</td>
    </tr>
    <tr><td colspan="5">암호화</td></tr>
    <tr>
        <td rowspan="3">12</td>
        <td rowspan="2">주문 상세보기 API</td>
        <td rowspan="2">/admin/orders/view/{ordersNo}</td>
        <td>07.16</td>
        <td>1h</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>1h 30min</td>
    </tr>
    <tr><td colspan="5">DB에서 불러오는 테이블이 너무 많았음</td></tr>
    <tr>
        <td rowspan="2">13</td>
        <td rowspan="2">결제확인 상태변경 API</td>
        <td rowspan="2">/admin/orders/paycheck/{ordersNo}</td>
        <td>07.16</td>
        <td>40min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>20min</td>
    </tr>
    <tr>
        <td rowspan="2">14</td>
        <td rowspan="2">운송장번호 등록 API</td>
        <td rowspan="2">/admin/orders/tnumcheck/{ordersNo}</td>
        <td>07.16</td>
        <td>30min</td>
        <td rowspan="2"><a href="">결과</a></td>
    </tr>
    <tr>
        <td>07.16</td>
        <td>15min</td>
    </tr>
</table>
