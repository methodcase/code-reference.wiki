    .directive('myCustom', function() {

    function drawCustom(name){
      return "<div>Hello "+ name+"</div>";
    }

    return {
      restrict: "A",
      template: "",
      scope: {
        name: '@'      
      },
    controller: function ($scope) {
        // you controller logic goes here
    },
    link: function ($scope, element, attrs) {
        // DOM manipulation and scope access available
        console.log($scope.name)
        element.html(drawCustom($scope.name))
    }
    };

**When used **
`<span myCustom name="Batman"/>`