## 1 ) Slice 목록
- likeSlice : 찜 목록과 관련된 상태 및 비동기 API 함수를 관리합니다.

- moiveDataSlice : 영화 데이터와 관련된 상태 및 비동기 API 함수를 관리합니다.

- mypageSlice : 마이페이지에서 사용되는 상태와 비동기 API 함수를 관리합니다.

- reviewSlice : 리뷰와 관련된 상태와 비동기 API 함수를 관리합니다.

- searchSlice : 검색과 관련된 상태와 비동기 API 함수를 관리합니다.

- signupSlice : 회원가입과 관련된 상태와 API 비동기 함수를 관리합니다.

- userSlice : 유저와 관련된 상태와 비동기 API 함수를 관리합니다.

<br>

### likeSlice
- 상태관리
  - islike : 현재 영화가 찜한 영화인지를 파악
  - likeMoiveList : 현재 유저의 찜 목록
  - isExceed : 찜 목록 개수 초과 여부 파악
  - error : 에러 메세지 저장

- reducer
  - resetLike : likeSlice 상태 초기화

- thunk를 이용한 비동기 API 처리
  - fetchAddLike : 찜 목록 추가
  - fetchRemoveLike : 찜 목록 삭제
  - fetchLikeList : 유저 찜 목록 확인
```javascript
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";
import { addLike, removeLike } from "../firebase/likeAPI";
import { getUser } from "../firebase/loginAPI";
import { sweetToast } from "../sweetAlert/sweetAlert";

// 찜 목록 추가
export const fetchAddLike = createAsyncThunk(
  "likeSlice/fetchAddLike",
  async (movieData, thunkAPI) => {
    try {
      addLike(movieData);
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 찜 목록 제거
export const fetchRemoveLike = createAsyncThunk(
  "likeSlice/fetchRemoveLike",
  async (movieId, thunkAPI) => {
    try {
      removeLike(movieId);
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 유저 찜 목록 불러오기
export const fetchLikeList = createAsyncThunk(
  "likeSlice/fetchLikeList",
  async (movieId, thunkAPI) => {
    try {
      const data = await getUser();
      return { data: data.likeList, movieId };
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

export const likeSlice = createSlice({
  name: "likeSlice",
  initialState: {
    islike: false,
    likeListMovieData: [],
    isExceed: false,
    error: "",
  },

  // likeSlice state 초기화
  reducers: {
    resetLike: (state) => {
      state.islike = false;
      state.likeListMovieData = [];
      state.isExceed = false;
      state.error = "";
    },
  },

  extraReducers: (builder) => {
    // 찜 목록 추가
    builder.addCase(fetchAddLike.fulfilled, (state, action) => {
      state.islike = true;
    });
    builder.addCase(fetchAddLike.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 찜 목록 제거
    builder.addCase(fetchRemoveLike.fulfilled, (state, action) => {
      state.islike = false;
    });
    builder.addCase(fetchRemoveLike.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 유저 찜 목록 불러오기
    builder.addCase(fetchLikeList.fulfilled, (state, action) => {
      state.islike = !!action.payload.data.find(
        (id) => id === action.payload.movieId
      );
      // 찜 목록이 100개 이상 이면 isExceed 값을 true 바꿈
      // 100개 이상일 경우 찜 목록 추가를 제한시킴
      state.isExceed = action.payload.data.length > 100;
    });
    builder.addCase(fetchLikeList.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });
  },
});
```
<br>

### moiveDataSlice
- 상태관리
  - action : 액션 영화 목록
  - comedy : 코미디 영화 목록
  - documentary : 다큐멘터리 영화 목록
  - horror : 호러 영화 목록
  - romance : 로맨스 영화 목록
  - topRated : 상위 영화 목록
  - trending : 최신 영화 목록
  - videoData : 영화 비디오 데이터 목록
  - nowPlayingData : 상영 중인 영화 데이터
  - error : 에러 메세지 (각각의 영화 데이터마다 존재)

- reducers
  - resetVideoData : videoData state 초기화
  - resetNowPlayData : nowPlayingData state 초기화

- thunk를 이용한 비동기 API 처리
  - fetchActionMovies : 액션 영화 목록 불러오기
  - fetchComedyMovies : 코미디 영화 목록 불러오기
  - fetchHorrorMovies : 호러 영화 목록 불러오기
  - fetchRomanceMovies : 로맨스 영화 목록 불러오기
  - fetchTopRatedMovies : 상위 영화 목록 불러오기
  - fetchTrendingMovies : 최신 영화 목록 불러오기
  - fetchVideoData : 영화 비디오 데이터 목록 불러오기
  - fetchNowPlayingMovie : 상영 중인 영화 데이터 불러오기
```javascript
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";
import {
  getActionMovies,
  getComedyMovies,
  getDocumentaryMovies,
  getHorrorMovies,
  getNowPlayingMovie,
  getRomanceMovies,
  getTopRatedMovies,
  getTrendingMovies,
  getVideoData,
} from "../api/movie";
import { sweetToast } from "../sweetAlert/sweetAlert";

// 액션 영화 목록
export const fetchActionMovies = createAsyncThunk(
  "movieDataSlice/fetchActionMovies",
  async (_, thunkAPI) => {
    try {
      const data = await getActionMovies();
      return data;
    } catch (error) {
      thunkAPI.rejectWithValue(error);
    }
  }
);

// 코미디 영화 목록
export const fetchComedyMovies = createAsyncThunk(
  "movieDataSlice/fetchComedyMovies",
  async (_, thunkAPI) => {
    try {
      const data = await getComedyMovies();
      return data;
    } catch (error) {
      thunkAPI.rejectWithValue(error);
    }
  }
);

// 다큐멘터리 영화 목록
export const fetchDocumentaryMovies = createAsyncThunk(
  "movieDataSlice/fetchDocumentaryMovies",
  async (_, thunkAPI) => {
    try {
      const data = await getDocumentaryMovies();
      return data;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 호러 영화 목록
export const fetchHorrorMovies = createAsyncThunk(
  "movieDataSlice/fetchHorrorMovies",
  async (_, thunkAPI) => {
    try {
      const data = await getHorrorMovies();
      return data;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 로맨스 영화 목록
export const fetchRomanceMovies = createAsyncThunk(
  "movieDataSlice/fetchRomanceMovies",
  async (_, thunkAPI) => {
    try {
      const data = await getRomanceMovies();
      return data;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 인기 영화 목록
export const fetchTopRatedMovies = createAsyncThunk(
  "movieDataSlice/fetchTopRatedMovies",
  async (_, thunkAPI) => {
    try {
      const data = await getTopRatedMovies();
      return data;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 최신 영화 목록
export const fetchTrendingMovies = createAsyncThunk(
  "movieDataSlice/fetchTrendingMovies",
  async (_, thunkAPI) => {
    try {
      const data = await getTrendingMovies();
      return data;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 현재 상영중인 영화 목록에서 랜덤으로 하나의 영화를 불러옴
export const fetchNowPlayingMovie = createAsyncThunk(
  "movieData/fetchNowPlayingMovie",
  async (_, thunkAPI) => {
    try {
      const data = await getNowPlayingMovie();
      return data;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 영화 비디오 데이터 => 기존 영화 데이터에 비디오 관련 데이터(상영시간, 관련영상 등)가 포함되어서 나옴
export const fetchVideoData = createAsyncThunk(
  "movieDataSlice/fetchVideoData",
  async (movieData, thunkAPI) => {
    try {
      const data = await getVideoData(movieData.id);
      // Themovie DB API에서 기존 영화 데이터와 다른 영화 비디오 데이터를 줄때가 있어서
      // title, name, original_name으로 기존 영화 데이터와 비디오 데이터를 비교하여 같지 않으면 그냥 기존 영화 데이터를 적용
      if (
        data.title !== movieData.title &&
        data.name !== movieData.name &&
        data.original_name !== movieData.original_name
      ) {
        // 비디오 데이터가 일치하지 않는 경우 기존 영화 데이터를 적용
        return movieData;
      }
      // 비디오 데이터가 일치하는 경우 비디오 데이터를 적용
      return data;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

export const movieDataSlice = createSlice({
  name: "movieDataSlice",
  initialState: {
    action: { data: [], error: "" },
    comedy: { data: [], error: "" },
    documentary: { data: [], error: "" },
    horror: { data: [], error: "" },
    romance: { data: [], error: "" },
    topRated: { data: [], error: "" },
    trending: { data: [], error: "" },
    videoData: { data: [], error: "" },
    nowPlayingData: { data: [], error: "" },
  },
  reducers: {
    // 비디오 데이터 초기화
    resetVideoData: (state, action) => {
      state.videoData = { data: [], error: "" };
    },
    resetNowPlayingData: (state, action) => {
      state.nowPlayingData = { data: [], error: "" };
    },
  },
  extraReducers: (builder) => {
    // 액션 영화 목록
    builder.addCase(fetchActionMovies.fulfilled, (state, action) => {
      state.action.data = action.payload;
    });
    builder.addCase(fetchActionMovies.rejected, (state, action) => {
      state.action.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 코미디 영화 목록
    builder.addCase(fetchComedyMovies.fulfilled, (state, action) => {
      state.comedy.data = action.payload;
    });
    builder.addCase(fetchComedyMovies.rejected, (state, action) => {
      state.comedy.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 다큐멘터리 영화 목록
    builder.addCase(fetchDocumentaryMovies.fulfilled, (state, action) => {
      state.documentary.data = action.payload;
    });
    builder.addCase(fetchDocumentaryMovies.rejected, (state, action) => {
      state.documentary.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 호러 영화 목록
    builder.addCase(fetchHorrorMovies.fulfilled, (state, action) => {
      state.horror.data = action.payload;
    });
    builder.addCase(fetchHorrorMovies.rejected, (state, action) => {
      state.horror.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 로맨스 영화 목록
    builder.addCase(fetchRomanceMovies.fulfilled, (state, action) => {
      state.romance.data = action.payload;
    });
    builder.addCase(fetchRomanceMovies.rejected, (state, action) => {
      state.romance.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 인기 영화 목록
    builder.addCase(fetchTopRatedMovies.fulfilled, (state, action) => {
      state.topRated.data = action.payload;
    });
    builder.addCase(fetchTopRatedMovies.rejected, (state, action) => {
      state.topRated.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 최신 영화 목록
    builder.addCase(fetchTrendingMovies.fulfilled, (state, action) => {
      state.trending.data = action.payload;
    });
    builder.addCase(fetchTrendingMovies.rejected, (state, action) => {
      state.trending.error = action.payload;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 영화 비디오 데이터
    builder.addCase(fetchVideoData.fulfilled, (state, action) => {
      state.videoData.data = action.payload;
    });
    builder.addCase(fetchVideoData.rejected, (state, action) => {
      state.videoData.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 현재 상영중인 영화
    builder.addCase(fetchNowPlayingMovie.fulfilled, (state, action) => {
      state.nowPlayingData.data = action.payload;
    });
    builder.addCase(fetchNowPlayingMovie.rejected, (state, action) => {
      state.nowPlayingData.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });
  },
});
```
<br>

### mypageSlice
- 상태관리
  - data: mypage 찜 목록, 리뷰 목록 데이터
  - page: 무한 스크롤에 이용할 페이지 번호
  - hasMore: 다음 페이지가 있는지 여부
  - limitPage: 페이지 당 데이터 수
  - isBlank: 현재 데이터가 존재하는지 파악
  - isLoading: 로딩 여부
  - error: 에러 메세지

- reducers
  - setMypageData : mypageData state 변경
  - setIsLoading : isLoading state 변경

- thunk를 이용한 비동기 API 처리
  - fetchFirstLikeList : 찜 목록 첫번째 페이지 불러오기
  - fetchLikeListPage : 찜 목록 페이지 데이터 불러오기
  - fetchFirstReviewMovieList : 리뷰 목록 첫번째 페이지 데이터 불러오기
  - fetchFirstReviewData : 리뷰 목록 페이지 데이터 불러오기
```javascript
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";
import { getFirstLikeList, getLikeListPage } from "../firebase/likeAPI";
import {
  getFirstReviewMovieList,
  getReviewMovieListPage,
} from "../firebase/reviewAPI";
import { sweetToast } from "../sweetAlert/sweetAlert";

// 찜 목록 첫번째 페이지 불러오기
export const fetchFirstLikeList = createAsyncThunk(
  "mypageSlice/fetchFirstLikeList",
  async (limitPage) => {
    const res = await getFirstLikeList(limitPage);
    return res;
  }
);

// 찜 목록 페이지 불러오기
export const fetchLikeListPage = createAsyncThunk(
  "mypageSlice/fetchLikeListPage",
  async ({ page, limitPage }) => {
    const res = await getLikeListPage(page, limitPage);
    return res;
  }
);

// 리뷰 첫번째 페이지 불러오기
export const fetchFirstReviewMovieList = createAsyncThunk(
  "mypageSlice/fetchFirstReviewMovieList",
  async (limitPage) => {
    const res = await getFirstReviewMovieList(limitPage);
    return res;
  }
);

// 리뷰 목록 페이지 불러오기
export const fetchReviewMovieListPage = createAsyncThunk(
  "mypageSlice/fetchReviewMovieListPage",
  async ({ page, limitPage }) => {
    const res = await getReviewMovieListPage(page, limitPage);
    return res;
  }
);

export const mypageSlice = createSlice({
  name: "mypageSlice",
  initialState: {
    data: [],
    page: 1,
    hasMore: false,
    limitPage: 20,
    isBlank: false,
    isLoading: false,
    error: "",
  },
  reducers: {
    // mypageData 변경을 위해 사용
    // movieInfo 창에서 찜 목록을 삭제하면 mypageData를 삭제 혹은 찜 목록을 추가하면 mypageData에 추가
    // 혹은 movieInfo 창에서 리뷰 목록을 삭제하면 mypageData를 삭제 혹은 리뷰를 작성하면 mypagData에 추가
    setMypageData: (state, action) => {
      state.data = action.payload;
    },
    setIsLoading: (state, action) => {
      state.isLoading = action.payload;
    },
  },
  extraReducers: (builder) => {
    // 찜 목록 첫번째 페이지 불러오기
    builder.addCase(fetchFirstLikeList.pending, (state, action) => {
      state.isLoading = true;
    });
    builder.addCase(fetchFirstLikeList.fulfilled, (state, action) => {
      state.isLoading = false;
      state.hasMore = false;
      const data = action.payload.docs.map((el) => el.data());
      state.data = data;
      state.isBlank = data.length === 0;
      state.page = action.payload.docs[action.payload.docs.length - 1];
      state.hasMore = action.payload.docs.length === state.limitPage;
    });
    builder.addCase(fetchFirstLikeList.rejected, (state, action) => {
      state.isLoading = false;
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 찜 목록 페이지 불러오기
    builder.addCase(fetchLikeListPage.fulfilled, (state, action) => {
      const data = action.payload.docs.map((el) => el.data());
      state.data = [...state.data, ...data];
      state.page = action.payload.docs[action.payload.docs.length - 1];
      state.hasMore = action.payload.docs.length === state.limitPage;
    });
    builder.addCase(fetchLikeListPage.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 리뷰 목록 첫번째 페이지 불러오기
    builder.addCase(fetchFirstReviewMovieList.fulfilled, (state, action) => {
      state.hasMore = false;
      const data = action.payload.docs.map((el) => el.data());
      state.data = data;
      state.isBlank = data.length === 0;
      state.page = action.payload.docs[action.payload.docs.length - 1];
      state.hasMore = action.payload.docs.length === state.limitPage;
    });
    builder.addCase(fetchFirstReviewMovieList.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 리뷰 목록 페이지 불러오기
    builder.addCase(fetchReviewMovieListPage.fulfilled, (state, action) => {
      const data = action.payload.docs.map((el) => el.data());
      state.data = [...state.data, ...data];
      state.page = action.payload.docs[action.payload.docs.length - 1];
      state.hasMore = action.payload.docs.length === state.limitPage;
    });
    builder.addCase(fetchReviewMovieListPage.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });
  },
});
```
<br>

### reviewSlice
- 상태관리
  - reviewData : 리뷰 데이터
  - isReview : 리뷰한 영화 인지 파악
  - page : 리뷰 목록 무한 스크롤 페이지
  - hasMore : 다음 페이지 존재 여부
  - limitPage : 한 페이지의 데이터 수
  - filter : { target: 필터기준, order: 정렬순서 },
  - error : 에러메세지

- reducers
  - changeFilter : filter state를 변경

- thunk를 이용하여 비동기 API 처리
  - fetchIsReview : 리뷰한 영화 인지를 확인
  - fetchFirstReviewData : 리뷰 목록 첫번째 페이지 데이터 불러오기
  - fetchReviewListPage : 리뷰 목록 페이지 데이터 불러오기
  - fetchAddReviewData : 리뷰 작성 후 기존 데이터 유지
  - fetchAddReview : 리뷰 작성
  - fetchEditReview : 리뷰 수정
  - fetchRemoveReview : 리뷰 삭제
  - fetchReportReview : 리뷰 신고
```javascript
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";
import {
  addReview,
  addReviewData,
  editReview,
  getFirstReviewList,
  getReviewListPage,
  removeReview,
  reportReview,
} from "../firebase/reviewAPI";
import { getUser } from "../firebase/loginAPI";
import { sweetToast } from "../sweetAlert/sweetAlert";

// 리뷰한 영화인지 확인
export const fetchIsReview = createAsyncThunk(
  "reviewSlice/fetchIsReview",
  async (movieId, thunkAPI) => {
    try {
      const user = await getUser();
      const isReview = user.reviewList.find((id) => id === movieId);
      return !!isReview;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 리뷰 목록 첫번째 페이지 불러오기
export const fetchFirstReviewData = createAsyncThunk(
  "reviewSlice/fetchFirstReviewData",
  async ({ movieId, limitPage, filter },thunkAPI) => {
    try{
      const { res, data } = await getFirstReviewList(movieId, limitPage, filter);
      return { res, data };
    }catch (error) {
      return thunkAPI.rejectWithValue(error);
    }

   
  }
);

// 리뷰 목록 페이지 불러오기
export const fetchReviewListPage = createAsyncThunk(
  "reviewSlice/fetchReviewListPage",
  async ({ movieId, page, filter }, thunkAPI) => {
    try {
      const { res, data } = await getReviewListPage(movieId, page, filter);
      return { res, data };
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 리뷰 작성 후 기존 데이터 유지
// 리뷰 작성 후 무한 스크롤로 불러온 기존 데이터에 작성한 리뷰 데이터를 추가
// 리뷰 작성 후에도 스크롤 유지 및 기존 데이터 유지
export const fetchAddReviewData = createAsyncThunk(
  "reviewSlice/fetchAddReviewData",
  async ({ movieId, page, filter }, thunkAPI) => {
    try {
      const { data, res } = await addReviewData(movieId, page, filter);
      return { data, res };
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 리뷰 추가
export const fetchAddReview = createAsyncThunk(
  "reviewSlice/fetchAddReview",
  async ({ movieData, newReviewData }, thunkAPI) => {
    try {
      await addReview(movieData, newReviewData);
      sweetToast("리뷰가 작성되었습니다.", "success");
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 리뷰 수정
export const fetchEditReview = createAsyncThunk(
  "reviewSlice/fetchEditReview",
  async ({ movieId, editData, newReviewData }, thunkAPI) => {
    try {
      await editReview(movieId, editData);
      return newReviewData;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 리뷰 삭제
export const fetchRemoveReview = createAsyncThunk(
  "reviewSlice/fetchRemoveReview",
  async ({ movieId, reviewId }, thunkAPI) => {
    try {
      await removeReview(movieId, reviewId);
      return reviewId;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 리뷰 신고
export const fetchReportReview = createAsyncThunk(
  "reviewSlice/fetchReportReview",
  async ({ movieId, reviewData }, thunkAPI) => {
    try {
      await reportReview(movieId, reviewData);
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

export const reviewSlice = createSlice({
  name: "revieSlice",
  initialState: {
    reviewData: [],
    isReview: false,
    page: 1,
    hasMore: false,
    limitPage: 5,
    filter: { target: "createdAt", order: "desc" },
    error: "",
  },
  reducers: {
    changeFilter: (state, action) => {
      state.filter = action.payload;
    },
  },
  extraReducers: (builder) => {
    // 리뷰한 영화인지 확인
    builder.addCase(fetchIsReview.fulfilled, (state, action) => {
      state.isReview = action.payload;
    });
    builder.addCase(fetchIsReview.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 리뷰 목록 첫번째 페이지 불러오기
    builder.addCase(fetchFirstReviewData.fulfilled, (state, action) => {
      state.reviewData = action.payload.data;
      state.hasMore = state.reviewData.length % state.limitPage === 0;
      state.page = action.payload.res.docs[action.payload.res.docs.length - 1];
    });
    builder.addCase(fetchFirstReviewData.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 리뷰 목록 페이지 불러오기
    builder.addCase(fetchReviewListPage.fulfilled, (state, action) => {
      state.reviewData = [...state.reviewData, ...action.payload.data];
      state.hasMore = state.reviewData.length % state.limitPage === 0;
      state.page = action.payload.res.docs[action.payload.res.docs.length - 1];
    });
    builder.addCase(fetchReviewListPage.rejected, (state, action) => {
      state.error = action.payload.message;
    });

   // 리뷰 추가
    builder.addCase(fetchAddReview.fulfilled, (state, action) => {
      state.isReview = true;
    });
    builder.addCase(fetchAddReview.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 리뷰 작성 후 기존 데이터 유지
    builder.addCase(fetchAddReviewData.fulfilled, (state, action) => {
      state.reviewData = action.payload.data;
      state.hasMore = (state.reviewData.length - 1) % state.limitPage === 0;
      state.page = action.payload.res.docs[action.payload.res.docs.length - 1];
      sweetToast("리뷰가 작성되었습니다.", "success");
    });
    builder.addCase(fetchAddReviewData.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 리뷰 수정
    builder.addCase(fetchEditReview.fulfilled, (state, action) => {
      state.reviewData = action.payload;
      sweetToast("수정이 완료되었습니다.", "success");
    });
    builder.addCase(fetchEditReview.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 리뷰 삭제
    builder.addCase(fetchRemoveReview.fulfilled, (state, action) => {
      state.reviewData = [
        ...state.reviewData.filter((data) => data.id !== action.payload),
      ];
      state.isReview = false;
      sweetToast("삭제가 완료되었습니다.", "success");
    });
    builder.addCase(fetchRemoveReview.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    // 리뷰 신고
    builder.addCase(fetchReportReview.fulfilled, () => {
      sweetToast("신고가 완료되었습니다.", "success");
    });
    builder.addCase(fetchReportReview.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });
  },
});
```
<br>

### searchSlice
- 상태관리
  - data : 검색 데이터
  - page : 검색 목록 무한 스크롤 페이지
  - hasMore : 다음 페이지 존재 여부
  - isBlank : 현재 데이터가 존재하는지 파악
  - error : 에러 메세지

- reducers
  - resetSearch : searchSlice 초기화

- thunk를 이용하여 비동기 API 처리
  - fetchTrendingPageMovies : 최신 영화 목록 데이터 불러오기
  - fetchSearchMovies : 영화 검색 목록 데이터 불러오기

```javascript
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";
import { getSearchData, getTrendingMovies } from "../api/movie";
import { sweetToast } from "../sweetAlert/sweetAlert";

// 최신 영화 데이터 목록 불러오기
export const fetchTrendingPageMovies = createAsyncThunk(
  "trendingPageSlice/fetchTrendingPageMovies",
  async (page, thunkAPI) => {
    try {
      const data = await getTrendingMovies(page);
      return data;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 영화 검색 목록 불러오기
export const fetchSearchMovies = createAsyncThunk(
  "searchSlice/fetchSearchMovies",
  async ({ keyword, page }, thunkAPI) => {
    try {
      const data = await getSearchData(keyword, page);
      return data;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

export const searchSlice = createSlice({
  name: "searchSlice",
  initialState: { data: [], page: 1, hasMore: true, isBlank: false, error: "" },
  reducers: {
    resetSearch: (state) => {
      state.data = [];
      state.page = 1;
      state.hasMore = true;
      state.isBlank = false;
    },
  },
  extraReducers: (builder) => {
    // 최신 영화 목록 페이지
    builder.addCase(fetchTrendingPageMovies.fulfilled, (state, action) => {
      // 기존 데이터에서 새로운 받은 데이터를 추가
      state.data = [...state.data, ...action.payload];
      // hasMore은 다음페이지 존재 여부
      // API에서 1page 당 20개의 데이터 제공
      // 20으로 나누었을때 나머지가 0이 아니라면 다음 페이지가 없으므로 이를 이용하여 다음페이지가 있는지를 파악
      state.hasMore = state.data.length % 20 === 0;
      state.page = state.page + 1;
    });
    builder.addCase(fetchTrendingPageMovies.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });

    builder.addCase(fetchSearchMovies.fulfilled, (state, action) => {
      state.isBlank = action.payload.length === 0;
      state.data = [...state.data, ...action.payload];
      state.hasMore = state.data.length % 20 === 0;
      state.page = state.page + 1;
    });
    builder.addCase(fetchSearchMovies.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
        "warning"
      );
    });
  },
});
```
<br>

### signupSlice
- 상태관리
  - isLoading: 로딩 상태
  - error: 에러 메시지

- thunk를 이용하여 비동기 API 처리
  - fetchSignup : 회원가입
```javascript
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";
import { signup } from "../firebase/signupAPI";
import { userSlice } from "./userSlice";
import { sweetToast } from "../sweetAlert/sweetAlert";

// 회원가입
export const fetchSignup = createAsyncThunk(
  "signupSlice/fetchSignup",
  async (
    { displayNameValue, uploadImg, emailValue, passwordValue, phoneValue },
    thunkAPI
  ) => {
    try {
      await signup(
        displayNameValue,
        uploadImg,
        emailValue,
        passwordValue,
        phoneValue
      );
      thunkAPI.dispatch(userSlice.actions.refreshUser());
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

export const signupSlice = createSlice({
  name: "signupSlice",
  initialState: {
    isLoading: false,
    error: "",
  },
  extraReducers: (builder) => {
    builder.addCase(fetchSignup.pending, (state) => {
      state.isLoading = true;
    });
    builder.addCase(fetchSignup.fulfilled, (state) => {
      state.isLoading = false;
    });
    builder.addCase(fetchSignup.rejected, (state, action) => {
      state.isLoading = false;
      state.error = action.payload.toString();
      if (state.error.includes("email-already-in-use")) {
        sweetToast("이미 사용중인 이메일 입니다!", "warning");
      } else {
        sweetToast(
          "알 수 없는 에러가 발생하였습니다.\n잠시후 다시 시도해 주세요.",
          "warning"
        );
      }
    });
  },
});
```
<br>

### userSlice
- 상태관리
  - data : user 데이터
  - isLoading : 로딩 상태
  - error : 에러 메세지
  - findEmailValue : 찾은 이메일
  - findPasswordValue : 비밀번호 변경 확인

- reducers
  - resetUser : user data 초기화

- thunk를 이용하여 비동기 API처리
  - fetchLogin : 
  - fetchSocialLogin : 
  - fetchLogout : 
  - fetchFindEmail : 
  - fetchChangePassowrd : 
  - fetchChangeProfile : 
  - fetchChangeLoginUserPw : 
```javascript
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";
import { getAuth } from "firebase/auth";
import { login, logout, socialLogin } from "../firebase/loginAPI";
import { sweetToast } from "../sweetAlert/sweetAlert";
import {
  changeLoginUserPw,
  changePassword,
  findEmail,
} from "../firebase/findAccountAPI";
import { updateUserProfile } from "../firebase/profileAPI";

// 로그인
export const fetchLogin = createAsyncThunk(
  "userSlice/fetchLogin",
  async ({ emailValue, passwordValue }, thunkAPI) => {
    try {
      await login(emailValue, passwordValue);
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 소셜 로그인
export const fetchSocialLogin = createAsyncThunk(
  "userSlice/fetchSocialLogin",
  async (type, thunkAPI) => {
    try {
      await socialLogin(type);
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 로그아웃
export const fetchLogout = createAsyncThunk(
  "userSlice/fetchLogout",
  async (_, thunkAPI) => {
    try {
      await logout();
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 이메일 찾기
export const fetchFindEmail = createAsyncThunk(
  "userSlice/fetchFindEmail",
  async ({ displayNameValue, phoneValue }, thunkAPI) => {
    try {
      const res = await findEmail(displayNameValue, phoneValue);
      return res;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 비밀번호 찾기 시 비밀번호 변경
export const fetchChangePassowrd = createAsyncThunk(
  "userSlice/fetchChangePassowrd",
  async ({ emailValue, phoneValue }, thunkAPI) => {
    try {
      const res = await changePassword(emailValue, phoneValue);
      return res;
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 프로필 변경
export const fetchChangeProfile = createAsyncThunk(
  "userSlice/fetchChangeProfile",
  async ({ uploadImg, displayNameValue }, thunkAPI) => {
    try {
      await updateUserProfile(uploadImg, displayNameValue);
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

// 로그인 상태 유저 비밀번호변경
export const fetchChangeLoginUserPw = createAsyncThunk(
  "userSlice/fetchChangeLoginUserPw",
  async ({ currentPw, newPw }, thunkAPI) => {
    try {
      await changeLoginUserPw(currentPw, newPw);
    } catch (error) {
      return thunkAPI.rejectWithValue(error);
    }
  }
);

export const userSlice = createSlice({
  name: "userSlice",
  // localstroage에 저장된 유저 데이터가 있을 경우 해당 데이터를 초기값으로 사용
  initialState: { data: JSON.parse(localStorage.getItem("user")) } || {
    data: "",
    isLoading: false,
    error: "",
    findEmailValue: "",
    findPasswordValue: "",
  },
  reducers: {
    // 유저 데이터 초기화
    resetUser: (state) => {
      state.data = "";
    },
    // 유저 데이터 업데이트
    refreshUser: (state) => {
      // 유저의 정보를 불러옴
      const user = getAuth().currentUser;
      // locatlstroage에 유저 정보 저장
      localStorage.setItem(
        "user",
        JSON.stringify({
          uid: user.uid,
          displayName: user.displayName,
          email: user.email,
          photoURL: user.photoURL,
        })
      );
      // 현재 유저 데이터를 data 저장
      state.data = {
        uid: user.uid,
        displayName: user.displayName,
        email: user.email,
        photoURL: user.photoURL,
      };
    },
    // 이메일 및 비밀번호 찾은 값 초기화
    resetFindAccountValue: (state) => {
      state.findEmailValue = "";
      state.findPasswordValue = "";
    },
  },
  extraReducers: (builder) => {
    // 로그인 
    builder.addCase(fetchLogin.pending, (state, action) => {
      state.isLoading = true;
    });
    builder.addCase(fetchLogin.fulfilled, (state, action) => {
      state.isLoading = false;
      // 현재 유저 정보를 불러옴
      const user = getAuth().currentUser;
      // 현재 유저 데이터를 data에 저장
      state.data = {
        uid: user.uid,
        displayName: user.displayName,
        email: user.email,
        photoURL: user.photoURL,
      };
      // localstorage에 유저 데이터를 저장
      localStorage.setItem(
        "user",
        JSON.stringify({
          uid: user.uid,
          displayName: user.displayName,
          email: user.email,
          photoURL: user.photoURL,
        })
      );
    });
    builder.addCase(fetchLogin.rejected, (state, action) => {
      state.isLoading = false;
      state.error = action.payload.toString();
      // firebase에서 보내는 에러 메세지를 통해 로그인 발생하는 에러 메세지 출력
      if (state.error.includes("auth/invalid-email")) {
        sweetToast("유효하지 않은 이메일 형식 입니다!", "warning");
      } else if (state.error.includes("auth/missing-email")) {
        sweetToast("존재하지 않는 이메일 입니다!", "warning");
      } else if (state.error.includes("auth/user-not-found")) {
        sweetToast("일치 하는 로그인 정보가 없습니다!", "warning");
        return;
      } else if (state.error.includes("auth/wrong-password")) {
        sweetToast("아이디 또는 비밀번호가 일치하지 않습니다!", "warning");
        return;
      } else if (state.error.includes("auth/too-many-requests")) {
        sweetToast(
          "많은 로그인 시도로 로그인이 일시적으로 제한됩니다!",
          "warning"
        );
      } else {
        sweetToast(
          "알 수 없는 에러가 발생하였습니다.\n잠시 후 다시 시도해 주세요.",
          "warning"
        );
      }
    });
    builder.addCase(fetchLogout.fulfilled, (state, action) => {
      state.data = "";
      localStorage.removeItem("user");
    });
    builder.addCase(fetchLogout.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 오류가 발생하였습니다.\n잠시 후 다시 시도해주세요.",
        "warning"
      );
    });

    // 소셜 로그인
    builder.addCase(fetchSocialLogin.rejected, (state, action) => {
      state.error = action.payload.toString();
      if (
        state.error.includes("auth/account-exists-with-different-credential")
      ) {
        sweetToast("이미 가입된 이메일 계정입니다!", "warning");
      }
    });

    // 이메일 찾기
    builder.addCase(fetchFindEmail.pending, (state, action) => {
      state.isLoading = true;
    });
    builder.addCase(fetchFindEmail.fulfilled, (state, action) => {
      state.isLoading = false;
      state.findEmailValue = action.payload;
    });
    builder.addCase(fetchFindEmail.rejected, (state, action) => {
      state.isLoading = false;
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 오류가 발생하였습니다.\n잠시 후 다시 시도해주세요.",
        "warning"
      );
    });

    // 비밀번호 변경
    builder.addCase(fetchChangePassowrd.pending, (state, action) => {
      state.isLoading = true;
    });
    builder.addCase(fetchChangePassowrd.fulfilled, (state, action) => {
      state.isLoading = false;
      state.findPasswordValue = action.payload;
    });
    builder.addCase(fetchChangePassowrd.rejected, (state, action) => {
      state.error = action.payload.message;
      sweetToast(
        "알 수 없는 오류가 발생하였습니다.\n잠시 후 다시 시도해주세요.",
        "warning"
      );
      state.isLoading = false;
    });


   // 프로필 변경
    builder.addCase(fetchChangeProfile.pending, (state, action) => {
      state.isLoading = true;
    });
    builder.addCase(fetchChangeProfile.fulfilled, (state, action) => {
      state.isLoading = false;
    });
    builder.addCase(fetchChangeProfile.rejected, (state, action) => {
      sweetToast(
        "알 수 없는 오류가 발생하였습니다.\n잠시 후 다시 시도해주세요.",
        "warning"
      );
      state.error = action.payload.message;
      state.isLoading = false;
    });

    // 로그인 상태 유저 비밀번호 변경
    builder.addCase(fetchChangeLoginUserPw.pending, (state, action) => {
      state.isLoading = true;
    });
    builder.addCase(fetchChangeLoginUserPw.fulfilled, (state, action) => {
      state.isLoading = false;
    });
    builder.addCase(fetchChangeLoginUserPw.rejected, (state, action) => {
      state.isLoading = false;
      state.error = action.payload.toString();
      if (state.error.includes("auth/wrong-password")) {
        sweetToast("현재 비밀번호가 일치하지 않습니다!", "warning");
        return;
      } else if (state.error.includes("auth/too-many-requests")) {
        sweetToast(
          "비밀번호 변경 시도가 많아 일시적으로 비밀번호 변경이 제한됩니다!",
          "warning"
        );
        return;
      } else {
        sweetToast(
          "알 수 없는 오류가 발생하였습니다.\n잠시 후 다시 시도해주세요.",
          "warning"
        );
      }
    });
  },
});
```
<br>

## 2 ) store
```javascript
import { configureStore, getDefaultMiddleware } from "@reduxjs/toolkit";
import { userSlice } from "../slice/userSlice";
import { searchSlice } from "../slice/searchSlice";
import { movieDataSlice } from "../slice/movieData.slice";
import { likeSlice } from "../slice/likeSlice";
import { reviewSlice } from "../slice/reviewSlice";
import { signupSlice } from "../slice/signupSlice";
import { mypageSlice } from "../slice/mypageSlice";

export const store = configureStore({
  reducer: {
    user: userSlice.reducer,
    movieData: movieDataSlice.reducer,
    search: searchSlice.reducer,
    like: likeSlice.reducer,
    review: reviewSlice.reducer,
    login: reviewSlice.reducer,
    signup: signupSlice.reducer,
    mypage: mypageSlice.reducer,
  },
  middleware: getDefaultMiddleware({
    serializableCheck: false,
  }),
});
```