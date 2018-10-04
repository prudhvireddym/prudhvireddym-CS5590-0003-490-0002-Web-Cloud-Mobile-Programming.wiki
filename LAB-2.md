                  #        TIC-TAC-TOE
                     



## TEAM 15
## PRAVEEN POLURI,PRUDHVI REDDY.M


### This is TIC-TAC-TOE game  developed using AngularJS,html,css.
### Tic-tac-toe (also known as noughts and crosses or Xs and Os) is a paper-and-pencil game for two players, X and O, who take turns marking the spaces in a 3×3 grid. The player who succeeds in placing three of their marks in a horizontal, vertical, or diagonal row wins the game.
![](https://www.athome.com/dw/image/v2/AAYZ_PRD/on/demandware.static/-/Sites-AtHome/default/dw8ddc6364/images/124217187.jpg?sw=1268&sh=1992&sm=fit)

## html code to declare title,to declare the winner,rest the game and importing the required JavaScript and bootstrap files.
`<!doctype html>
<html ng-app="ngOughts">
<head>
    <title>Lab-2 - Tic-Tac-To</title>
    <link rel="stylesheet" href="Tictac.css">
</head>
<body ng-controller="BoardCtrl">
<div class="row" align="center">
    <!--Header Title-->
    <header><b>TIC-TAC-TOE</b></header>

</div>
<div align="center">
    <!--Declaring the winner, using the below code-->
    <h1 style="color: whitesmoke; font-size: 50px;" ng-show="board.won" ng-cloak>{{board.winning_marker}} Is the winner!</h1>
</div>
<div  align="center">
    <table align="center">
        <tr ng-repeat="row in board.grid">
            <td ng-repeat="cell in row" ng-click="board.playCell(cell)" ng-class="{'winning': cell.winning}">
                <span ng-bind="cell.marker"></span>
            </td>
        </tr>
    </table>
    <!--Below button is used to reset the game as it  is at the start-->
    <button class="btn" ng-click="board.reset()">Reset</button>
</div>

<!--Importing The required Javascript and bootstrap file-->
<script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/angularjs/1.0.7/angular.js"></script>
<script src="//maxcdn.bootstrapcdn.com/bootstrap/3.3.1/js/bootstrap.min.js"></script>
<script type="text/javascript" src="app.js"></script>
</body>
</html>`

# Javascript file with all comments in the code:
`var app = angular.module('ngOughts', ['ng']);

(function() {
    var Board = (function(){

        <!--Declaring and initializing various variables used in the game -->

        var SIZE, EMPTY, NOUGHT, CROSS, PLAYER_MARKERS, Cell;

        SIZE = 3;
        EMPTY = ' ';
        NOUGHT = 'O';
        CROSS = 'X';
        PLAYER_MARKERS = [NOUGHT, CROSS];

        Cell = (function() {
            function Cell(marker){
                this.marker = marker;
                this.winning = false;
            }
            Cell.prototype.mark = function(marker) {
                this.marker = marker;
            }
            Cell.prototype.hasBeenPlayed = function() {
                return this.marker != EMPTY;
            }
            return Cell;
        })();

        <!--Used to call the reset fuction-->
        function Board() {
            this.reset();
        }

        <!--Resetting the board using below algorithm-->
        Board.prototype.reset = function(){
            this.currentPlayer = 0;
            this.grid = [];
            this.won = false;
            this.gameGoingOn = true;

            <!--Using 2 loops to push all the boxes to be empty-->

            for(var i=0; i < SIZE; i++) {
                var row = [];

                for(var j=0; j < SIZE; j++) {
                    row.push(new Cell(EMPTY));
                }

                this.grid.push(row);
            }

            return this.grid;
        };

        <!--Checking Rows and returning NOUGHTS or CROSS if they equal to 3-->
        Board.prototype._checkRow = function(rowIndex) {
            var numberOfNoughts = 0;
            var numberOfCrosses = 0;

            for(var columnIndex = 0; columnIndex < SIZE; columnIndex++) {
                var cell = this.grid[rowIndex];
                cell = cell[columnIndex];
                var cellMarker = cell.marker;
                if(cellMarker == EMPTY) {
                    return false;
                }
                if(cellMarker == NOUGHT) {
                    numberOfNoughts++;
                } else if(cellMarker == CROSS) {
                    numberOfCrosses++;
                }
            }

            if(numberOfNoughts == SIZE) {
                return NOUGHT;
            } else if(numberOfCrosses == SIZE) {
                return CROSS;
            }
        };

        <!--Checking Colums and returning NOUGHTS or CROSS if they equal to 3-->
        Board.prototype._checkColumn = function(columnIndex) {
            var numberOfNoughts = 0;
            var numberOfCrosses = 0;

            for(var rowIndex = 0; rowIndex < SIZE; rowIndex++) {
                var cell = this.grid[rowIndex][columnIndex];
                var cellMarker = cell.marker;
                if(cellMarker == EMPTY) {
                    return false;
                }
                if(cellMarker == NOUGHT) {
                    numberOfNoughts++;
                } else if(cellMarker == CROSS) {
                    numberOfCrosses++;
                }
            }

            if(numberOfNoughts == SIZE) {
                return NOUGHT;
            } else if(numberOfCrosses == SIZE) {
                return CROSS;
            }
        }

        <!--Checking Diagonals and returning NOUGHTS or CROSS if they equal to 3-->
        Board.prototype._checkDiagonal1 = function() {
            var numberOfNoughts = 0;
            var numberOfCrosses = 0;

            for(var i = 0; i<SIZE; i++) {
                var cellMarker = this.grid[i][i].marker;
                if(cellMarker == EMPTY) {
                    return false;
                }
                if(cellMarker == NOUGHT) {
                    numberOfNoughts++;
                } else if(cellMarker == CROSS) {
                    numberOfCrosses++;
                }
            }

            if(numberOfNoughts == SIZE) {
                return NOUGHT;
            } else if(numberOfCrosses == SIZE) {
                return CROSS;
            }
        }

        <!--Checking Other Diagonals and returning NOUGHTS or CROSS if they equal to 3-->
        Board.prototype._checkDiagonal2 = function() {
            var numberOfNoughts = 0;
            var numberOfCrosses = 0;

            for(var i = 0; i<SIZE; i++) {
                var cellMarker = this.grid[i][SIZE-i-1].marker;
                if(cellMarker == EMPTY) {
                    return false;
                }
                if(cellMarker == NOUGHT) {
                    numberOfNoughts++;
                } else if(cellMarker == CROSS) {
                    numberOfCrosses++;
                }
            }

            if(numberOfNoughts == SIZE) {
                return NOUGHT;
            } else if(numberOfCrosses == SIZE) {
                return CROSS;
            }
        }

        Board.prototype._setWinner = function(marker) {
            this.won = true;
            this.winning_marker = marker;
            this.gameGoingOn = false;
        };

        <!--Marking the Row or Column or diagonal when they won the game-->

        Board.prototype._markWinnerRow = function(rowIndex) {
            for(var i = 0; i<SIZE; i++) {
                this.grid[rowIndex][i].winning = true;
            }
        }

        Board.prototype._markWinnerColumn = function(columnIndex) {
            for(var i = 0; i<SIZE; i++) {
                this.grid[i][columnIndex].winning = true;
            }
        }

        Board.prototype._markWinnerDiagonal1 = function() {
            for(var i = 0; i<SIZE; i++) {
                this.grid[i][i].winning = true;
            }
        }

        Board.prototype._markWinnerDiagonal2 = function() {
            for(var i = 0; i<SIZE; i++) {
                this.grid[i][SIZE-i-1].winning = true;
            }
        }


        <!--This below Function is used to check for winner at every turn-->

        Board.prototype.checkWinner = function() {
            var rowIndex = 0;
            var columnIndex = 0;
            var diagonal1 = 0;
            var diagonal2 = 0;

            for(rowIndex=0; rowIndex < SIZE; rowIndex++) {
                var val = this._checkRow(rowIndex);
                if(val) {
                    this._setWinner(val);
                    this._markWinnerRow(rowIndex);
                }
            }

            for(columnIndex = 0; columnIndex < SIZE; columnIndex++) {
                val = this._checkColumn(columnIndex);
                if(val) {
                    this._setWinner(val);
                    this._markWinnerColumn(columnIndex);
                }
            }

            val = this._checkDiagonal1();
            if(val) {
                this._setWinner(val);
                this._markWinnerDiagonal1();
            }

            val = this._checkDiagonal2();
            if(val) {
                this._setWinner(val);
                this._markWinnerDiagonal2();
            }
        };

        <!--This fuction is used to switch players after every turn -->

        Board.prototype.playCell = function(cell) {
            if(!(this.gameGoingOn)) {
                return;
            }
            if(cell.hasBeenPlayed()) {
                return;
            }
            cell.mark(this.currentPlayerMarker());
            this.checkWinner();
            this.switchPlayer();
        };

        Board.prototype.currentPlayerMarker = function() {
            return PLAYER_MARKERS[this.currentPlayer];
        }

        Board.prototype.switchPlayer = function() {
            this.currentPlayer = 1 - this.currentPlayer;
        }

        return Board;
    })();

    angular.module('ngOughts').factory('Board', function(){
        return Board;
    });

}).call(this);



app.controller('BoardCtrl', function($scope, Board){
    $scope.board = new Board;
});
`
# Output of TIC-TAC-TOE:
 ![](https://drive.google.com/open?id=1O05HAGCqO9AICidaa9RmEZP28eehQ2NB)

# Here’s the winning screen of TIC-TAC-TOE:
 ![](https://drive.google.com/open?id=1CkWAK-w4h4pz6lkJI8phOiMDleIGMGCu)


# VIDEO SEARCH (USING YOUTUBE API)

## Here is the output search for the keyword search of "Hello"
![](https://drive.google.com/open?id=17L5cg2IgS-lq2RKC8F9Ao0KdLRGKSHrw)

Here is the HTML code for Youtube API with comments in the code:
`<!DOCTYPE html>
<html lang="en">
    <head>

        <title>YouTube Video Search</title>

        <!-- Importing Required Scripts,Stylesheets etc..-->
        <script src="https://code.jquery.com/jquery-2.1.3.min.js"></script>
        <script src="js/app.js"></script>
        <script src="https://apis.google.com/js/client.js?onload=initialize"></script>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.3.2/css/bootstrap.min.css">
        <link rel="stylesheet" href="css/style.css">

    </head>
    <body>

        <!--Declaring youtube header which redirects to the homepage on clicking-->
        <header>
            <h1 class="text-center"><a href="index.html"><b>YouTube</b> Video Search</a></h1>
        </header>

        <!--Declaring a row class and using bootstrap to auto adjust on different screens-->
        <div class="row">
            <div class="col-md-8 col-md-offset-2">
                <form action="#">
                    <!--Declaring both text input fields and submit fields-->
                    <p><input type="text" id="search" placeholder="Search for any Video" autocomplete="on" class="form-control" /></p>
                    <p><input type="submit" value="Search" class="form-control btn btn-primary w100"></p>
                </form>
                <div id="results"></div>
            </div>
        </div>
        
            </body>
</html>` 


Here is the javascript file with comments in the code for each block:
 `function tplawesome(e, t) {
    res = e;
    for (var n = 0; n < t.length; n++) {
        res = res.replace(/\{\{(.*?)\}\}/g, function (e, r) {
            return t[n][r]
        })
    }
    return res
}

$(function () {
    <!--The below code gets executed once the submit button is pressed-->
    $("form").on("submit", function (e) {
        e.preventDefault();
        // prepare the request
        var req = gapi.client.youtube.search.list({
            part: "snippet",
            type: "video",

            q: $("#search").val(),
            //NO of videos retrieveed
            maxResults: 20,
            order: "relevance",
            //Only the videos published after the below date
            publishedAfter: "2012-01-01T00:00:00Z"
        });
        // execute the request
        req.execute(function (response) {
            var results = response.result;
            $("#results").html("");
            $.each(results.items, function (index, item) {
                $.get("tpl/item.html", function (data) {
                    //The title of the video is stored in the title and same for video id
                    $("#results").append(tplawesome(data, [{"title": item.snippet.title, "videoid": item.id.videoId}]));
                });
            });
            resetVideoHeight();
        });
    });

    $(window).on("resize", resetVideoHeight);
});

function resetVideoHeight() {
    $(".video").css("height", $("#results").width() * 9 / 16);
}
<!--On initializing the window the API and other gets loaded-->
function initialize() {
    gapi.client.setApiKey("AIzaSyA6A3HSCa7DbFllkD2_OGpB2uDA4kqwvZ4");
    gapi.client.load("youtube", "v3", function () {
        // youtube api is ready
    });
}`

Here is the CSS stylesheet:
`body { background: whitesmoke; }
b {font-family: Impact; }
header a { color: dodgerblue; text-decoration: none; }
header a:hover { text-decoration: none; }
form { margin-top: 20px; }
form, #results { padding: 0 20px; }
.item { margin-bottom: 25px;
    display: block;
    margin-left: auto;
    margin-right: auto;
    width: 40%;}
.w100 { width: 100%; }

.btn-primary { background: #FF1E1E; border-color: white; }
.btn-primary:hover, .btn-primary:active, .btn-primary:focus { background: #ff795c;  border-color: #F0E68C; }`


