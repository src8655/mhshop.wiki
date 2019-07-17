### 회원수정 API(/api/member/loginupdate)
■ request

    get
      params:
        id = 사용자ID
        password = 비밀번호
        name = 이름
        phone = 연락처
        email = 이메일
        zipcode = 우편번호
        addr = 주소
        mockToken = 인증키

■ response

    200 : 성공
      MemberVo : 회원정보
    400 : 실패
      인증키가 없을 때
    401 : 실패
      사용자정보가 없을 때


■ 실제동작코드

- Controller
> 
	public ResponseEntity<JSONResult> loginUpdate(
			@AuthUser MemberVo authMember,
			@ModelAttribute @Valid RequestMemberJoinDto dto,
			BindingResult result
			) {
		// 유효성검사
		if(result.hasErrors()) return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(result.getAllErrors().get(0).getDefaultMessage()));
		
		MemberVo memberVo = dto.toVo();
		memberVo.setId(authMember.getId());
		
		// 수정요청
		boolean isSuccess = memberService.edit(memberVo);

		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(isSuccess));
	}

- Service
>
	// 회원수정
	@Override
	public boolean edit(MemberVo memberVo) {
		int result = memberDao.update(memberVo);
		return result == 1;
	}




■ TC CODE

	@Test
	public void testE회원수정() throws Exception {
		ResultActions resultActions;
		
		// 회원 로그인
		resultActions = mockMvc.perform(post("/api/member/login")
				.param("id", "test_id1")
				.param("password", "testpassword1!")
				.contentType(MediaType.APPLICATION_JSON));
		// 응답이 200 인지
		MvcResult mvcResult = resultActions
		.andExpect(status().isOk())
		.andReturn();
		

		// 로그인키 가져오기
		String content = mvcResult.getResponse().getContentAsString();
		JsonParser Parser = new JsonParser();
		JsonObject jsonObj = (JsonObject) Parser.parse(content);
		String mockToken = jsonObj.get("data").getAsString();
		System.out.println(mockToken);
		
		// 회원정보 불러오기
		resultActions = mockMvc.perform(put("/api/member/loginupdate")
				.param("id", "test_id1")
				.param("password", "testpassword1!")
				.param("name", "cname")
				.param("phone", "01033244343")
				.param("email", "test_email3@naver.com")
				.param("zipcode", "test_zipcode3")
				.param("addr", "test_addr3")
				.param("mockToken", mockToken)
				.contentType(MediaType.APPLICATION_JSON));
		// 응답이 200 인지
		resultActions.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.data", is(true)));
		
	}