# 2015-08-19

## Attendees
* Kristian Hellang
* Damian Hickey
* Sebastian Lambla
* Ryan Riley

## Minutes

[8/19/15, 1:06:26 PM] Ryan Riley: Quick agenda:

1. Review what went well over the past year?
2. What do we want to do differently this year?
3. Seb to present new governance model
4. State of the spec:
  - MidFunc
  - BuildFunc
  - Other keys

[8/19/15, 1:06:33 PM] Ryan Riley: That's what I propose at least.

[8/19/15, 1:07:16 PM] Ryan Riley: I think 3 will push us in varying directions depending on what we want to adopt / change / revolutionize.

[8/19/15, 1:07:16 PM] Sebastien Lambla: Does Khellang has a preference for moving the spec conversation forward in the agenda?

[8/19/15, 1:07:31 PM] Sebastien Lambla: I'd rather have 3 at the end

[8/19/15, 1:07:43 PM] Ryan Riley: I would imagine so. I wasn't sure of the order. Okay, let's move spec updates to the top.

[8/19/15, 1:08:59 PM] Kristian Hellang: yeah, the reason I want it to get done is that vNext func stuff is fubar without it

[8/19/15, 1:29:59 PM] Ryan Riley: Agenda:
1. Status of MidFunc and BuildFunc spec

[8/19/15, 1:31:30 PM] Sebastien Lambla: https://github.com/openrasta/owin.spec/

[8/19/15, 1:31:35 PM] Ryan Riley: https://github.com/openrasta/owin.spec/blob/master/spec/middleware-1.0.0-draft.1.md

[8/19/15, 1:34:01 PM] Scott Koon: I'm stuck in a meeting

[8/19/15, 1:34:18 PM] Ryan Riley: Join when you can, Scott!

[8/19/15, 1:35:08 PM] Ryan Riley: TODO: standardize on "middleware" rather than "middleware components" or "middlewares." (Even Skype agrees.)

[8/19/15, 1:35:37 PM] Ryan Riley: TODO: clarify build-time and runtime expectations.

[8/19/15, 1:35:58 PM] Ryan Riley: TODO: specify when OnInit and OnDispose may be called.

[8/19/15, 1:36:28 PM] Ryan Riley: TODO: determine versioning strategy

[8/19/15, 1:37:28 PM] Damian Hickey: Composition is independent of startup vs runtime

[8/19/15, 1:37:40 PM] Damian Hickey: OnInit and OnDispose is scoped to composition

[8/19/15, 1:43:50 PM] Ryan Riley: Require extension method off BuildFunc

[8/19/15, 1:44:47 PM] Ryan Riley: Goal of BuildFunc is that it should work across IAppBuilder, IApplicationBuilder, and other implementations without much (i.e. 0m) work.

[8/19/15, 1:44:56 PM] Damian Hickey: Interop+

[8/19/15, 1:45:03 PM] Damian Hickey: Composibilty

[8/19/15, 1:46:13 PM] Damian Hickey: FubuMVC is doubling down on OWIN

[8/19/15, 1:46:34 PM] Ryan Riley: Need to consider grandfathering problem, but we should still be specific enough for users to correctly identify interoperable OWIN middleware.

[8/19/15, 1:50:07 PM] Ryan Riley: 	TODO: stop being under-normative

[8/19/15, 1:51:13 PM] Ryan Riley: TODO: Host an official registry of OWIN supported middleware.

[8/19/15, 1:51:48 PM] Ryan Riley: TODO: Spend more time on OWIN website to curate interoperable middleware.

[8/19/15, 1:58:32 PM] Ryan Riley: NOTE: Nowin cannot currently implement BuildFunc correctly.

[8/19/15, 2:00:50 PM] Ryan Riley: NOTE: vNext is not OWIN-compatible. Can we do anything about this? Should we?

[8/19/15, 2:02:13 PM] Damian Hickey: https://github.com/aspnet/Home/wiki/DNX-structure#layering

[8/19/15, 2:02:27 PM] Damian Hickey: https://raw.githubusercontent.com/wiki/aspnet/Home/images/dnxDiagram.png

[8/19/15, 2:04:31 PM] Ryan Riley: NOTE: MS does not appear to be on the OWIN bandwagon.

[8/19/15, 2:04:58 PM] Ryan Riley: NOTE: we should still be able to build on top of dnx without needing to build on top of vNext.

[8/19/15, 2:09:02 PM] Ryan Riley: TODO: Owin.Hosting on top of Application Host layer (alternative to Microsoft.AspNet.Hosting)

[8/19/15, 2:09:24 PM] Kristian Hellang: https://github.com/aspnet/dnx/blob/dev/src/Microsoft.Dnx.ApplicationHost/DefaultHost.cs

[8/19/15, 2:10:34 PM] Ryan Riley: NOTE: need to be more open on how we work. We are limited by bandwidth.

[8/19/15, 2:11:25 PM] Ryan Riley: Push brands of OSS projects rather than building the OWIN brand. Compat and composition rather than replacement.

[8/19/15, 2:12:15 PM] Ryan Riley: GOAL: stick to managing specs and push for compatibility.

[8/19/15, 2:13:54 PM] Kristian Hellang:             builder(props => next => env => Task.CompletedTask);

[8/19/15, 2:14:37 PM] Damian Hickey: https://github.com/damianh/DynamicKatanaPipeline <- just a trick

[8/19/15, 2:15:29 PM] Ryan Riley: TODO: describe MidFactoryFunc in the MidFunc spec.

[8/19/15, 2:15:46 PM] Kristian Hellang:

    public delegate Task AppFunc(IDictionary<string, object> env);

    public delegate AppFunc MidFunc(AppFunc next);

    public delegate MidFunc MidFactoryFunc(IDictionary<string, object> props);

    public delegate void BuildFunc(MidFactoryFunc factory);

[8/19/15, 2:15:53 PM] Ryan Riley: TODO: firmer requirements for server / host implementations.

[8/19/15, 2:18:08 PM] Ryan Riley: TODO: investigate deeper ReSharper support. DEPENDS ON: well defined, clear spec.

[8/19/15, 2:19:46 PM] Kristian Hellang: http://jeremydmiller.com/2015/08/06/gutting-fubumvc-and-rebooting-as-jasper/

[8/19/15, 2:20:07 PM] Damian Hickey: http://jeremydmiller.com/2015/08/06/gutting-fubumvc-and-rebooting-as-jasper/

[8/19/15, 2:20:15 PM] Kristian Hellang: The OWIN AppFunc is going to be the new behavior. We’re keeping the behavior graph model for specifying which middleware goes where, but this time we’re planning to use Roslyn to compile code at runtime for composing all the middleware for a single route or message type into one OWIN AppFunc. We have high hopes that doing this will lead to easier to understand exception stack traces and a significantly more efficient runtime pipeline than the current FubuMVC model. We’ll also support MidFunc, but it won’t be encouraged.

[8/19/15, 2:20:21 PM] Damian Hickey: "We’re going to fully embrace OWIN internally as a replacement for FubuMVC’s behavior model."

[8/19/15, 2:21:22 PM] Damian Hickey: " We’re betting big on the future of OWIN servers, middleware, and community — even though I’ve been known to gripe about OWIN on Twitter from time to time. "

[8/19/15, 2:22:18 PM] Damian Hickey: "We’re going to stop using the Routing module from ASP.Net in favor of a new routing engine for OWIN based on the Trie algorithm"

[8/19/15, 2:22:23 PM] Damian Hickey: "Dropping support for System.Web altogether. It’s OWIN or nothing baby."

[8/19/15, 2:23:40 PM] Damian Hickey: http://www.continuousimprover.com/2015/07/ingredients-for-well-designed-owin_29.html

[8/19/15, 2:24:11 PM] Damian Hickey: http://www.continuousimprover.com/2015/07/ingredients-for-well-designed-owin_21.html

[8/19/15, 2:28:38 PM] Ryan Riley: TODO: reach out to Thinktecture regarding OWIN interop.

[8/19/15, 2:28:50 PM] Ryan Riley: GOAL: prepare new specs in tandem with new implementations.

[8/19/15, 2:29:36 PM] Ryan Riley: Topic change: governance model

[8/19/15, 2:29:50 PM] Ryan Riley: Elections have not worked out.

[8/19/15, 2:30:33 PM] Ryan Riley: Have not done a good job of keeping involved those who are and continue to work on OWIN (may change over time).

[8/19/15, 2:30:45 PM] Ryan Riley: Every discussion and decision is time bound.

[8/19/15, 2:30:57 PM] Ryan Riley: Voting is by majority only based on those with interest.

[8/19/15, 2:31:24 PM] Ryan Riley: 2 week period of discussion following proposal before a vote.

[8/19/15, 2:31:32 PM] Ryan Riley: (I'm missing some of the details.)

[8/19/15, 2:31:54 PM] Ryan Riley: Monthly phone call (Skype probably) to track progress and handle votes.

[8/19/15, 2:32:12 PM] Ryan Riley: Any proposal must have two, independent implementations before it becomes a standard.

[8/19/15, 2:34:42 PM] Ryan Riley: Governance: Visible agenda, monthly calls (with meeting notes), circle of voters is any circle that has voted someone into the circle (anyone with no objections), and no proposal becomes standard until at least two, independent implementations.

[8/19/15, 2:36:11 PM] Ryan Riley: NEED: logo, revised web site noting new goals of interop and composability.

[8/19/15, 2:38:37 PM] Ryan Riley: TODO: propose change in governance model. (Assigned to Ryan)

[8/19/15, 2:39:09 PM] Ryan Riley: 2 week vote due date.

[8/19/15, 2:40:03 PM] Ryan Riley: TODO: create a Github issue with meeting notes.

[8/19/15, 2:40:27 PM] Ryan Riley: Topic change: versioning scheme