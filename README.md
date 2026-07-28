1. How to run: There is only one screen where I am showing the searching procedure. First, when the client comes to this screen, it shows a "Start your search" text field and a popular destinations list (I kept only 6 places). After pressing the text field, the search location appears where the user can select a place or can write any place in the text field. During typing in the search field, "onLocationQueryChanged" is being called, which debounces the API call for 200ms so that the API is not hit for every keystroke. After choosing a location, it automatically redirects to "Select Dates", where the first selected date will be the check-in date and the last selected date will be the check-out date (the client can pick dates again and again). If the client doesn't select any date, it will automatically collect 2 days from today. Once the date are selected, the client will automatically redirect to "Select Guest Size". Following this, the "Price Range" appears. The client can choose any price range or can leave it by pressing the search button. After pressing the search button, the search results appear.

There is a filter bar first, where the client can filter by selecting the date, guest list, price range, instant booking, and rating. After that, it shows all the available property cards. For each property, it shows the image, rating (if available), property details, per-day rent (BDT), and total rent.

By SSE (Server-Sent Events) streaming, the backend streams properties one by one, and the UI shows them continuously in real time as they arrive. Moreover, if the client scrolls infinitely and comes within 200px of the bottom, it calls "loadMoreProperties()", which fetches the "pagination.next" URL and appends new items to the list.

If the client creates a new search using new filters or uses pull-to-refresh, then it starts a new search. Also, if the client goes back from the search results, then it calls "resetToInitialState()", and it clears:

Selected location + query text
Check-in / check-out dates
Adults, children, and infants counts
Min/max price, instant booking, and rating filters
Search results, total count, and pagination URL

So, navigating back to Search gives a completely clean slate.


2. State Management: I used GetX for state management because it rebuilds the UI automatically using .obs and Obx(). Every state variable uses .obs. Widgets wrapped in Obx(() => ...) automatically rebuild the UI when the data changes. It helps me to write less code than with setState().

Since I used the Model–View–Controller (MVC) pattern via GetX, the controller holds all reactive state, so the views and widgets wrapped in Obx() automatically rebuild the UI.

There are some updates that I would make if I had more time. For example, location permission feature could be added at the starting of the application. Moreover, some extra features could be added in the filter section.
